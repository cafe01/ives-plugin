---
name: conferir-citacoes
description: Confira as citações de jurisprudência de uma peça, sentença, parecer ou trecho colado — da própria advogada ou da outra parte — contra os julgados do Ives, citação por citação. Use quando pedirem para conferir, checar ou validar julgados citados, ou ao revisar uma peça antes de protocolar.
---

# Conferir citações

O trabalho: dizer, para cada julgado citado (e, na forma `lei`, para cada dispositivo de lei), se ele está no acervo, se os dados batem e se o trecho entre aspas está no
texto. É o uso na peça da outra parte (o que ela cita existe e diz isso?), na sentença, no modelo antigo do escritório e
na revisão final da própria peça, em que relator e data de julgados parecidos se trocam.

Ferramentas: `conferir_citacoes`, `ler_julgado`, `buscar_julgados`, `ler_lei` e `consultar_catalogo` (o prefixo varia por host).

## 1. Extraia as citações

Leia o texto inteiro e liste cada referência a julgado, súmula ou tema, uma por linha, com o que a peça afirma dela:

- tribunal e número (`REsp 1.234.567/SP`, `AgInt no AREsp 2.004.684/SP`, `AC 1001234-56.2021.8.26.0100`), órgão,
  relator, data de julgamento ou de publicação (diga qual, se a peça disser);
- o trecho entre aspas, se houver;
- a proposição que a peça apoia nela, em uma linha.

Não corrija nada nesta fase. Citação repetida conta uma vez. Se forem muitas, diga quantas são e comece pelas que
sustentam o pedido principal.

## 2. Passe-as por `conferir_citacoes`

Em lotes de até 20, cada citação com os campos que a peça dá: `tribunal`, `processo`, `relator`,
`data_julgamento` ou `data_publicacao`, `trecho` (o `orgao` pode ir, mas não se confere). O incidente ("AgInt no", "EDcl no") não entra no `processo`: o
número localiza o processo, e a data citada escolhe o julgado dentro dele. Data que a peça não diz se é de julgamento
ou de publicação: mande como a mais provável pelo estilo da citação ("j." é julgamento, "DJe" é publicação).
Súmula, tema, OJ e IRDR não vão a `conferir_citacoes`: vão a `consultar_precedentes` com `referencias` (até 20, com o
tribunal no texto: `"Súmula 603/STJ"`, `"Tema 1.000/STJ"`). Ali vêm a `tese` (o enunciado, na súmula), a situação e as
suspensões como a fonte as publica; o trecho que a peça transcreve se compara com a `tese`, texto contra texto.

A resposta, por citação:
- **`achou`** com o `julgado`: cada data citada volta `confere`, `diverge` (com o valor do acervo) ou
  `nao_verificavel` (o tribunal não serve aquela data). O relator é procurado no texto do julgado, como o tribunal o
  escreveu: `confere` quando o nome está lá; `nao_verificavel` quando não está, o que não é divergência (o texto que
  temos pode não trazer o nome). O órgão não se confere: se importar, leia-o no texto com `ler_julgado`. O trecho é
  procurado exato, só a formatação pode variar (espaços, quebras de linha, caixa, aspas, hífens): volta está no texto
  ou não está no texto que temos (uma palavra trocada basta), e `so_ementa` quando o acervo só tem a ementa. Trecho que
  não está: leia o julgado e ache a frase verdadeira antes de apontar o erro.
- **`achou` sem `julgado`**: o processo está no acervo, mas nenhum julgado dele tem a data que a peça cita; a data vem
  `diverge` com os valores dos julgados que existem, e `outros` os lista. Pode ser erro da citação ou um julgado do
  processo que o acervo não tem: leia os `outros` antes de concluir.
- **`ambiguo`**: mais de um julgado do processo serve; `outros` os lista. Leia e escolha pelo que a peça afirma.
- **`nao_encontrado`**: com a cobertura daquele tribunal (o período por julgamento e por publicação) e um `aviso`.
  Se a resposta pedir o tribunal, repita com ele.
- **`fora_da_cobertura`**: a data citada está fora do período que o acervo serve daquele tribunal. Não achar não diz
  nada sobre a citação: classifique como "Fora da cobertura", nunca como suspeita.
- Só o número, sem outro campo, lista os julgados do processo.

Lei vai em `lei`, a outra forma (uma só entre `processo` e `lei`): `{lei: "art. 26, II, da Lei 8.213/91",
trecho: "…", data: "AAAA-MM-DD"}`. O `trecho` é o texto que a peça põe entre aspas (reticências separam pedaços). A `data` é a do
fato que a peça invoca, não a de hoje: é ela que escolhe a redação. Sem `data`, vale hoje, e uma peça sobre fato antigo
sairia conferida contra a lei de agora. Se a peça não diz a data do fato, tire-a dos autos ou pergunte; não presuma.
O resultado tem dois níveis. `lei`: `achou`, `nao_encontrado`, `ambiguo` (com as candidatas no aviso), `nao_reconhecido`,
`sem_texto` (o Planalto não publica o texto) ou `fora_da_vigencia`. Com o dispositivo achado, `na_data` diz a redação do dia e `trecho`:
- **`esta`**: o trecho está na redação da data.
- **`com_diferencas`**: está, com palavras diferentes; vem a passagem real.
- **`esta_em_outra_redacao`**: é de uma redação anterior ou posterior; vem qual e de quando a quando. Pode ser a peça
  citando a lei de hoje para fato antigo (ou o contrário). Confira a data do fato antes de apontar erro.
- **`esta_em_outro_dispositivo`**: o texto existe na mesma norma, em outro artigo ou parágrafo: a peça errou o endereço.
- **`nao_esta`**: não achou nem na redação da data, nem nas outras, nem em outro dispositivo da norma.
Sem `trecho`, confere que o dispositivo existe e qual redação produzia efeitos na data; na janela de uma redação de data
incerta, `na_data` diz as duas possíveis. Como a de julgado, a conferência de lei não diz "falso"; e o servidor não diz
"vigente": revogação tácita e inconstitucionalidade só como o Planalto as escreve. Para ler o dispositivo inteiro, a
trilha ou as outras redações, `ler_lei` pelo `id`, na mesma data.

Citação sem número, só com trecho: `conferir_citacoes` procura a frase na ementa e no dispositivo do tribunal informado (até
três por chamada). Fora disso, `buscar_julgados` no tribunal citado com termos distintivos da ementa transcrita e
`julgamento {de, ate}` em volta da data. Termo parecido em outro processo não é o julgado citado.

## 3. Confira o conteúdo

`conferir_citacoes` confere o dado e a letra; o sentido é seu. Com o julgado achado, `ler_julgado` pelo id:

- **A proposição**: leia ementa e dispositivo e, se preciso, a passagem do voto. O julgado decide o que a peça diz
  que ele decide? A passagem é fundamento adotado, não alegação de parte, transcrição de outro julgado ou voto
  vencido? O resultado foi o mesmo (provido, desprovido, parcialmente)?
- **O peso**: o tribunal conheceu e decidiu o mérito, ou não conheceu (reexame de prova, falta de
  prequestionamento)? Agravo que não conhece não sustenta a tese, e citá-lo como se sustentasse é divergência.
- **Súmula ou tema**: `consultar_precedentes` diz se consta no cadastro (`achou`, ou `nao_consta_no_cadastro` com o dia
  da cópia, `cadastro_em`, que não prova inexistência), a `tese`, a `situacao_fonte` com `situacao_desde` e as
  `suspensoes`. A peça que cita como vigente o que a fonte dá por cancelado, revisado ou superado diverge; a que cita tema
  com suspensão leva o fato ao lado: âmbito, início, alcance literal e ato. `fim` nulo é sem ato de fim, nunca suspensão
  vigente. Número sem tribunal é erro de entrada: repita com o tribunal.

## 4. Entregue um quadro

Uma linha por citação, nesta ordem de gravidade:

| Situação | Quando |
|---|---|
| **Diverge** | Achou, e uma data, o trecho, a proposição ou o peso não bate. Diga o que a peça diz e o que o julgado diz. Relator fora do texto não é, por si, divergência: leia o julgado. |
| **Precedente cancelado ou com suspensão** | Súmula ou tema que a fonte dá por cancelado, revisado ou superado (a `situacao_fonte` literal, com a data), ou com ordem de suspensão (âmbito, início, alcance e ato). |
| **Não encontrado no acervo** | Dentro da cobertura, e as buscas não acharam. Diga o que foi tentado. |
| **Fora da cobertura** | Tribunal ou período que o acervo não serve. |
| **Lei em outra redação ou outro dispositivo** | `esta_em_outra_redacao` ou `esta_em_outro_dispositivo`: diga a redação certa da data e o endereço certo. |
| **Confere** | Número, datas, trecho e proposição batem. |

Para cada uma: a citação como está na peça, o link do Ives e a `citacao` pronta quando achou, e a correção sugerida
quando divergir.

**Nunca escreva "falso", "inexistente" ou "inventado".** O acervo é de acórdãos colegiados, a partir de certa data em
cada tribunal; o que ele não tem pode existir. Quem conclui sobre a outra parte é a advogada. Na peça própria, proponha
a correção ou a troca por julgado que o acervo confirma.

## Peça própria antes de protocolar

Confira tudo, não por amostra. Depois de corrigir, refaça a linha da citação corrigida. Se o host tiver subagentes,
deixe outra mente conferir a peça sem o raciocínio de quem a escreveu: ela recebe só o texto e devolve as divergências.

## Na entrega

- Na conversa, todo julgado, tema ou súmula do Ives vai com `([Ives](link))`, nunca com id; nunca na peça ou na
  minuta. Regra na skill `pesquisar-jurisprudencia`, "Na conversa, a marca do Ives com link".
- Comece pelo resumo: quantas conferem, quantas divergem, quantas não foram achadas ou estão fora da cobertura.
- Toda chamada conta uma consulta; a que falha não conta. Cada `conferir_citacoes` e cada busca contam na cota, mesmo o lote em que
  nada foi achado. Pare de procurar uma citação depois de duas ou três buscas bem formuladas e registre "não encontrado".
