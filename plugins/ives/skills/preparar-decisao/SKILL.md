---
name: preparar-decisao
description: Trabalho do gabinete (juiz, desembargador, assessoria) sobre um processo, com o Ives — triagem do que vincula e de tema com suspensão, conferência das citações das duas partes, o quadro do que as partes invocaram e a minuta ainda não enfrentou (CPC, art. 489, § 1º, VI), como decide o órgão que revisa e o valor do dano moral pelo método bifásico. Use quando o pedido vier do gabinete ou falar em triagem, sobrestamento, prognóstico, valor da indenização, minuta de sentença, voto ou decisão. Entrega fatos e quadros, e prognóstico ou minuta quando pedidos; a decisão é do juiz.
---

# Preparar a decisão

O trabalho: dar ao gabinete os fatos que a decisão de um processo precisa enfrentar. Sobrestar, aplicar, distinguir e
superar é juízo de quem decide. Por padrão, entregue o quadro, não a conclusão: nada de "o processo deve ser suspenso",
"o precedente não se aplica" ou "é caso de distinguir" sem que o gabinete peça.

Quando o gabinete pedir **prognóstico** ("procedência ou improcedência?", "qual o valor?") ou a **minuta**, entregue,
marcado como estimativa, com o quadro ao lado: o juiz pede o que precisa para decidir. Se ele decidir diferente, siga a
decisão dele e complete a fundamentação com a lei, o contrato, a prova e o precedente que a sustentam. Fundamento só
em princípio é frágil diante do órgão revisor; diga isso, uma vez, se for o caso.

Ferramentas: `consultar_precedentes`, `conferir_citacoes`, `buscar_julgados`, `ler_julgado`, `ler_lei`, `buscar_leis` e `consultar_catalogo`. O método de pesquisa é o de
`pesquisar-jurisprudencia` e a conferência de julgado é a de `conferir-citacoes`. Aqui está só o que o gabinete faz a
mais.

## Sigilo do processo

As peças, a minuta e os dados das partes ficam no agente. Ao servidor vão só:

- números de precedente, em `consultar_precedentes.referencias` (`"Tema 1.289/STJ"`);
- citações estruturadas, em `conferir_citacoes`: tribunal, número do julgado citado, relator, datas e o trecho que a
  peça atribui a ele, entre aspas;
- termos de busca jurídicos, escritos como o tribunal escreve.

Nunca vão: a peça ou a minuta, nem trechos delas que não sejam a transcrição atribuída a um julgado; nome, documento
ou qualificação das partes; valores e fatos do caso; o número do processo em julgamento. Diga isso quando o gabinete
perguntar: o servidor registra as chamadas da conta, e é só isso que ele vê.

## (a) Triagem do processo

1. Leia a inicial e a contestação, ou o recurso e as contrarrazões, pelo método de `entender-caso`. Anote as questões
   de direito, o tribunal, o ramo, o grau, o rito (juizado especial: quem revisa é a turma recursal) e a fase (se há
   recurso especial ou extraordinário interposto, por exemplo). Confira o nome das partes no processo, não na fala.
   - **Cronologia do dano antes da excludente.** Qual fato causou o dano, e a excludente alegada atua sobre ele? Força
     maior de um trecho, de um dia ou de um evento posterior ao fato gerador não rompe o nexo daquele fato.
   - **Contestação padronizada.** Marque o que não corresponde aos autos (outro aeroporto, partes no plural, "acórdão
     recorrido" em primeiro grau, falta de documento que está juntado). É fato do processo, e o juiz decide o que fazer
     com ele.
2. Para cada questão, `consultar_precedentes` com `consulta` nos termos do tribunal e `tribunais` (o do caso, o superior do
   ramo e o STF). Numa chamada à parte, os números que as peças invocam, em `referencias`, até 20.
3. Ponha a `questao` de cada candidato ao lado da questão do processo.
   Tema com questão vizinha não é o tema do processo; diga o grau de aderência e o porquê.
4. **Suspensão antes de tudo.** Para cada tema com `suspensoes`, compare o fato oficial com o processo:
   - o `ambito` alcança o tribunal do processo?
   - o `alcance`, no texto da fonte, alcança o grau e a fase? "Recursos especiais e agravos em recurso especial" não
     é o mesmo que "em primeiro e segundo graus";
   - `inicio` e `ato`; o `fim` só quando a fonte publica o fim. `fim` nulo é sem ato de fim, nunca suspensão vigente:
     mostre a situação da fonte (`situacao_fonte`, `datas`) ao lado da falta de ato, sem dizer se a suspensão acabou.
   - Quando o `alcance` vem genérico ("suspensão nacional ... CPC, art. 1.035, § 5º") e a decisão de suspensão tem
     recorte próprio, veja como o órgão revisor o lê: `buscar_julgados` no tribunal que o revisa (a turma recursal é tribunal próprio, `TJES-TR`) com `"Tema N" suspensão` e os
     termos da questão, e `ler_julgado` com `consulta` a passagem que delimita. Entregue o texto oficial e a delimitação lida,
     lado a lado.
   - Compare o `alcance` com o que a parte diz dele. "Suspensão nacional dos processos" alegada sobre um tema cujo
     alcance é "recursos especiais e agravos em recurso especial" é divergência a apontar.
5. Entregue primeiro os temas com suspensão cujo texto pode alcançar o processo: o `alcance` transcrito, o ato, a
   `url_oficial` e a pergunta ao juiz. Depois, por questão, o que vincula (CPC, art. 927), com a situação como a fonte
   a escreve e desde quando.

## (b) Conferência das duas partes

Uma peça por vez, com o método de `conferir-citacoes`. Extraia tudo o que a peça cita (julgados, súmulas, temas e
trechos entre aspas) e passe os julgados por `conferir_citacoes` em lotes de 20. Súmula e tema vão a
`consultar_precedentes` com `referencias`; o trecho que a peça transcreve se compara com a `tese`.

Um relatório por peça, nesta ordem:

1. diverge: campo, trecho ou proposição, com o que a peça diz e o que o acervo ou o cadastro dá;
2. precedente que a fonte dá por cancelado, revisado ou superado (a `situacao_fonte`, com a data), ou com ordem de
   suspensão;
3. não encontrado, com a cobertura do tribunal, ou `nao_consta_no_cadastro` com o `cadastro_em`. Confira no `consultar_catalogo` o período que o tribunal
   serve por data de publicação: julgado publicado antes dele está fora da cobertura, e não deve parecer citação
   suspeita;
4. confere.

Escreva "diverge" e "não encontrado no acervo", nunca "falso" ou "má-fé": quem qualifica a conduta da parte é o juiz.

## (c) O quadro do art. 489, § 1º, VI

O dispositivo fala em "enunciado de súmula, jurisprudência ou precedente invocado pela parte". O quadro cobre tudo o
que as partes invocaram, não só o precedente qualificado.

1. **A lista.** De (b), cada súmula, tema e julgado comum invocado, com a parte e a proposição que ela tira dele.
2. **Súmula e tema.** `consultar_precedentes` em lote: tese ou enunciado, questão, situação e os `processos` (o `papel`
   diz o caso-líder; nulo quando a fonte não o dá com certeza). Os fundamentos determinantes estão no voto condutor do
   caso-líder: `buscar_julgados` com `processo` (o `rotulo`) e o tribunal, e `ler_julgado` com `consulta` nos
   termos da questão. Sem item, o caso-líder não está no acervo: diga isso e indique a `url_oficial`.
3. **Lei invocada.** Cada dispositivo que as partes e a minuta citam se lê em `ler_lei` na redação da data que o caso pede
   (`data`, em regra a do fato) e se confere em `conferir_citacoes`, forma `lei`; a redação de hoje pode não ser a que rege
   o fato. Data incerta traz as redações possíveis: a escolha é direito intertemporal, da decisão. Veja
   `pesquisar-jurisprudencia`, "A lei".
4. **Julgado comum.** `conferir_citacoes` o localiza; `ler_julgado` dá a ementa, as datas e o dispositivo, que diz se decidiu
   o mérito, e o texto diz o órgão e o relator, como o tribunal os escreveu.
5. **A minuta.** Leia-a no agente e marque cada item: enfrenta (cita e dá a razão de seguir ou afastar), só menciona,
   ou não enfrenta.

| Invocado | Por quem | O que a parte tira dele | Tese ou ementa, situação | Fundamento determinante (passagem lida) | Na minuta |
|---|---|---|---|---|---|

O precedente cancelado ou superado também se enfrenta: o fato oficial (a situação da fonte e a data) é o material da
superação, e a redação é do juiz.

## (d) Quem revisa

O órgão que julga o recurso contra a decisão (a câmara ou a turma do tribunal, a turma do superior) o gabinete sabe;
se não, pergunte. `buscar_julgados` com `limite: 0`, o tribunal dele (e `tipo`) e os termos da questão: a contagem dá
a distribuição por ano. O órgão não é filtro: está no texto de cada julgado, e é lendo que se separa o que
aquela câmara ou turma julgou. Com `cita` (`"Tema 1.289/STJ"`), os acórdãos que citam o precedente. Leia
alguns antes de afirmar como o órgão decide: citar não diz se aplicou ou afastou.
Entregue números e duas ou três ementas lidas. Não preveja o resultado do recurso.

## (e) O valor (dano moral)

Quando há pedido de dano moral, o gabinete quase sempre pergunta o valor. Use o método bifásico:

1. **Valor-base do grupo de casos.** No tribunal do órgão revisor, `buscar_julgados` com os termos do fato (`"perda de conexão" pernoite`,
   `"material cirúrgico" negativa`) e `tipo`, desde a data que importa (`periodo {de}`). Leia três a cinco ementas,
   de preferência do próprio órgão revisor (o texto diz quem julgou), e anote, de cada uma, o fato que pesou e o valor
   fixado ou mantido. Entregue a faixa, com o processo, o órgão e a data
   de cada valor. Valor que só aparece na busca, sem leitura, não entra.
2. **Circunstâncias do caso.** Liste as que agravam e as que atenuam, cada uma com a referência nos autos (duração,
   gravidade, assistência prestada, o que se perdeu, conduta da parte depois do fato). Tese vinculante sobre dano moral
   (por exemplo, a que afasta o dano presumido) entra aqui: diga quais circunstâncias concretas a atendem.
3. **O valor**, dentro da faixa, com uma frase sobre o porquê. Abaixo do pedido não gera sucumbência recíproca
   (Súmula 326/STJ); diga-o se a minuta for fixar menos.

## (f) A minuta, quando pedida

- **O mérito por item.** Pedido com várias partes (vários materiais, várias verbas) vai em quadro: item, devido ou não,
  fundamento. Prosa por item confunde quem lê.
- **Prova pelo ID e por quem a juntou.** "Voucher juntado com a contestação (ID …)", não "o autor juntou". Errar a
  autoria da prova é erro de fato na sentença.
- **Julgado citado na minuta vai com a ementa inteira**, nunca só a referência, o último item ou um resumo: frase de
  entrada com órgão, classe, número e relator; bloco recuado, sem aspas, `EMENTA:` com o cabeçalho em caixa alta e
  todos os itens corridos como publicados, passagens decisivas em negrito sublinhado, e a referência entre parênteses
  no fim. Forma completa e exemplos na seção 5 da skill `produzir-peca`; vale igual para sentença, voto e decisão.
- **Precedente fora do acervo.** Distinga pela transcrição que a própria parte fez ("segundo a transcrição da
  contestação"), dizendo que o julgado não foi lido.
- **Dispositivo no formato do gabinete.** Base dos honorários, consectários e marcos (correção e juros, Lei nº
  14.905/2024) seguem o que o juiz usa. Não importe tese recente de câmara sobre honorários ou juros sem perguntar.
  No juizado, sem custas nem honorários em primeiro grau (Lei nº 9.099/1995, art. 55); relatório dispensado (art. 38).
- **Antes de entregar**, passe o quadro (c) contra a minuta pronta: precedente invocado pela parte e não enfrentado é
  causa de nulidade.

## Na entrega

- Na conversa, todo julgado, tema ou súmula do Ives vai com `([Ives](link))`, nunca com id; nunca na peça ou na
  minuta. Regra na skill `pesquisar-jurisprudencia`, "Na conversa, a marca do Ives com link".
- Abra com a suspensão, se houver; depois, o que mais pesa na decisão.
- Cada fato do cadastro vai com a `url_oficial` e o `cadastro_em` (o dia da cópia do cadastro oficial).
- Toda chamada conta uma consulta; a que falha não conta. `consultar_precedentes` e `conferir_citacoes` contam uma por chamada, o lote inteiro.
- Exemplos dos fluxos, com precedentes reais: [references/casos.md](references/casos.md).
