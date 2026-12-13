---
name: pesquisar-jurisprudencia
description: Pesquise jurisprudência brasileira pelo Ives para uma questão jurídica ou uma fundamentação, com precedentes qualificados, catálogo, busca lexical e leitura focada, e entregue uma nota de pesquisa conferida. Use quando as ferramentas MCP do Ives estiverem disponíveis. Para o caso, a peça, as citações de um texto e o trabalho do gabinete sobre um processo há skills próprias (entender-caso, produzir-peca, conferir-citacoes, preparar-decisao).
---

# Pesquisar jurisprudência com o Ives

Ferramentas: `consultar_catalogo`, `consultar_precedentes`, `buscar_julgados`, `ler_julgado`, `conferir_citacoes`, `ler_lei` e `buscar_leis` (o prefixo varia por host). Não invente
ferramenta, filtro ou campo.

## O método

1. **Delimite e escolha os tribunais.** Escreva para você a questão, a parte, o tribunal do caso e a data de corte.
   Chame `consultar_catalogo` uma vez por pesquisa: sem filtro dá uma linha por tribunal com o `ramo`; com `tribunais`, o
   recorte servido, quantos julgados têm data de julgamento e de publicação, e os campos servidos (processo e as duas
   datas). Campo que um tribunal não serve não se filtra nem se confere ali. Tribunal fora do acervo não se prova
   por busca vazia.
   `buscar_julgados` exige `tribunais`, e não há busca no acervo inteiro. Escolha antes de buscar:
   - o tribunal do caso;
   - os superiores do ramo: STJ na justiça estadual e na federal, TST no trabalho, TSE no eleitoral, STM no militar;
   - o STF.

   Para ver como decidem outros tribunais do mesmo ramo, nomeie-os também (os TJs, os TRFs ou os TRTs, pelo `ramo` do
   `consultar_catalogo`). Cada tribunal a mais custa tempo; o ramo inteiro só quando a questão pede o panorama.
2. **Comece pelo vinculante.** `consultar_precedentes` com `consulta` nos termos da questão e `tribunais` (o superior do
   ramo e o STF; o tribunal do caso para IRDR e IAC) traz súmulas e temas com questão, tese, situação e suspensões; a
   busca é por palavras, todas exigidas, na questão e na tese. Com `referencias`, até 20 numa consulta (`"Tema 1.046/STF"`,
   `"Súmula 435/STJ"`, `"IRDR 12/TJSP"`); `tribunais` não vale com `referencias`. Número sem tribunal é erro: o mesmo
   número existe em tribunais diferentes. O que não cabe vem por `proximo_cursor`.
   - Confira a `questao` contra a do caso; questão parecida não é a mesma questão.
   - `situacao_fonte`, `situacao_desde` e `datas` (`afetacao`, `julgamento`, `transito`) vêm como a fonte os publica,
     literais; o que ela não dá vem nulo. Cite a situação com as palavras da fonte e a data dela.
   - Tema com `suspensoes` é a primeira coisa a dizer ao usuário: âmbito, início, `alcance` como a fonte o escreve e o
     `ato`. `fim` nulo quer dizer sem ato de fim, nunca suspensão vigente: diga o que o cadastro mostra e não conclua.
   - O acórdão que fixou a tese: `processos` traz cada processo com a chave, o `rotulo` como a fonte escreve e o `papel`
     (`caso_lider`, `representativo`…; nulo quando a fonte não o dá com certeza, como nas controvérsias do STJ). Para
     ler, `buscar_julgados` com `processo` (o rótulo) e o tribunal. Sem item, ele não está no acervo: use a
     `url_oficial`.
   - `nao_consta_no_cadastro` vem com `cadastro_em`, o dia da cópia do cadastro oficial: não prova que o precedente não
     existe.
3. **Veja a distribuição antes de ler.** `buscar_julgados` com `limite: 0` devolve só a contagem exata (`total`,
   `por_tribunal`, `por_ano`, `por_tipo`): julgados com todos os termos. Relator e órgão julgador não são filtro nem faceta: os nomes estão no texto de cada julgado, como o
   tribunal os escreveu. Para saber como a câmara ou o relator do caso decide, busque no tribunal do caso, leia os
   julgados e veja no texto quem julgou. `cita` (`"Tema 1.046/STF"`, `"art. 489 do CPC"`) traz os julgados que
   citam o precedente ou o artigo. Citar não é aplicar: o julgado pode afastar o precedente; leia antes de afirmar.
4. **Escreva como o tribunal escreve** (abaixo).
5. **Leia focado** e confirme que a passagem é fundamento adotado (abaixo).
6. **Procure o contrário, de propósito.** Uma busca com os termos da tese oposta (`-` para tirar o que polui), no
   mesmo tribunal e no superior. Divergência entre órgãos é informação, não ruído.
7. **Confira cada citação antes de entregar.** Use a `referencia` que `ler_julgado` monta: ela traz o tribunal, o número e
   as datas de julgamento e de publicação que o tribunal serve. Órgão e relator, quando a citação os pede, vêm do texto
   do julgado, como o tribunal os escreveu. Passe todas as citações da entrega por `conferir_citacoes`,
   num lote, com o trecho entre aspas que você vai transcrever. Citação que não nasceu no Ives (peça alheia,
   modelo antigo, memória do modelo) se confere com `conferir-citacoes`. Se não achar, diga "não encontrado no
   acervo" e a cobertura daquele tribunal, nunca "inexistente".
8. **Cite poucos, fortes e diferentes entre si**: de dois a quatro por ponto central, de órgãos, graus ou posições
   diferentes. Itens com `iguais` alto (a mesma ementa no mesmo tribunal) são ementa de modelo: uma posição só, com a contagem.
9. **Saiba o que vincula quem** (abaixo).
10. **Pare quando a questão estiver sustentada.** Mais buscas por citações equivalentes custam cota e contexto.

## A lei: ler_lei e buscar_leis

O Ives serve a legislação federal (constituição, emendas, leis, decretos-leis, medidas provisórias, decretos), com o
texto como o Planalto o publica e as redações anteriores de cada dispositivo. Estaduais e municipais não estão. Lei
citada de memória não é fonte conferida: leia-a.

- **Pelo nome, como se escreve na peça.** `ler_lei` com `referencias` (até 10 por chamada, uma consulta):
  `"CDC art. 14 § 3º"`, `"art. 7º, parágrafo único, da LC 150"`, `"arts. 186 e 927 do CC"`, ou a `chave` de uma resposta
  (`L8078.1990:art14:par3`). Só a norma (`"LC 150"`) traz o texto, ou o sumário quando é longa. Referência ilegível, sem
  a norma, com nome que o servidor não conhece ou que serve a mais de uma norma volta como erro, com o formato ou as
  candidatas: escolha entre elas, não adivinhe.
- **A data é do caso.** `data` é obrigatória: AAAA-MM-DD ou `"hoje"`. A redação que vale é a que produzia efeitos no
  dia que o caso pede (o do fato, em regra), não a de hoje. Escolher essa data é juízo seu; o servidor serve qualquer
  uma e não a escolhe. Se a peça não diz a data, tire-a dos autos ou pergunte; não presuma.
- **O que volta.** `status`: `achou`; `nao_encontrado` (a norma ou o dispositivo não está no acervo: não prova que não
  exista); `fora_da_vigencia` (a data cai antes do início ou depois do fim da norma, as duas datas certas; o servidor
  não troca de norma sozinho: o art. 85 do CPC/2015 não é o do CPC/1973); `nao_existia_na_data` (a norma vigia, mas o
  dispositivo pedido não existia no dia: um § ou inciso incluído por lei posterior; `redacao_mais_proxima` traz a primeira
  redação dele com `desde` e a lei que a deu, nulo e `incerta` quando a data da lei não se prova; o item não traz `texto`:
  não cite o caput como se fosse o dispositivo). `texto` traz o dispositivo com os filhos, e o
  caput na trilha (`trilha`): leia a trilha antes de concluir. `redacao` diz desde quando a redação produz efeitos, por
  qual fórmula da cláusula de vigência (`publicacao`, `prazo`, `data_expressa`), até quando e quem a deu (`dada_por`).
- **Data incerta.** Quando a cláusula de vigência não tem fórmula fixa (vigência composta, "produção de efeitos",
  medida provisória que caiu e o texto anterior que voltou), `desde_origem` vem `incerta`, com a `clausula` literal; na
  data dentro da janela, `redacoes_possiveis` traz as duas redações que podem valer, em vez de escolher uma. Qual vale é
  direito intertemporal: leve as duas ao usuário e diga de que depende a escolha.
- **Para se orientar.** `ver: "sumario"` mostra a árvore da norma com a faixa de artigos; `ver: "historico"`, todas as
  redações do dispositivo, cada uma com desde, a fórmula, até e quem a deu. Os dois pedem uma referência só.
- **Sem o número da lei.** `buscar_leis` com os termos da lei ou do instituto ("superendividamento", `"hora extraordinária"`),
  na mesma sintaxe de `buscar_julgados` (por palavras, não por sentido), no texto vigente dos artigos; `normas` restringe
  a uma ou mais leis ("CLT", "LC 150" ou a chave). Cada item traz a `chave`, a norma, o rótulo e o trecho. Ato de efeito
  concreto (crédito, denominação) fica fora da busca e continua legível em `ler_lei`. A lista não esgota o tema; leia o
  dispositivo em `ler_lei`, na data do caso.
- **O que o Planalto escreve, literal.** `norma.situacao_fonte` ("Revogada pela Lei nº…") e `notas` ("Vide ADI nº…") são o
  texto da fonte: leia-os e cite. Revogação tácita e inconstitucionalidade que o Planalto não marca não estão no
  servidor. Nunca escreva "vigente" como conclusão sobre a lei.
- **Da lei aos julgados.** A `chave` do dispositivo é também o filtro de `buscar_julgados` (`cita`, com
  `tribunais`). A citação vai até o inciso: peça o dispositivo que importa ("art. 85, § 11, do CPC", "art. 5º, LXXIV, da
  CF"); o parágrafo e o caput trazem também os incisos deles; a alínea é cortada no inciso, com aviso. Citar o
  dispositivo não é aplicá-lo; leia antes de afirmar.

## Sigilo quando a pesquisa serve a um processo

O servidor registra as chamadas da conta. Quando a pesquisa é para um caso concreto, vão a ele só termos jurídicos,
escritos como o tribunal escreve, números de precedente e citações estruturadas. Nunca: nome, documento ou
qualificação das partes (pessoa ou empresa), o número do processo do cliente, valores e fatos do caso. Bom:
`"plano de saúde" negativa "material cirúrgico" "junta médica"`. Ruim: a mesma busca com o nome da operadora ré.

## Cobertura antes de concluir ausência

O `consultar_catalogo` diz, por tribunal, o período servido por data de julgamento e por data de publicação, que podem ser bem
diferentes. Julgado publicado antes do início servido não está no acervo: é fora da cobertura, não "não encontrado".
Diga isso ao usuário, para que uma citação verdadeira e antiga não pareça falsa.

## As duas variantes

- **Advogado.** A tese vem antes. A pesquisa a sustenta ou a contradiz; o contrário encontrado no passo 6 é o que a
  outra parte vai citar, e a peça precisa responder a ele ou distingui-lo.
- **Juiz e assessoria.** O vinculante e a suspensão são o primeiro passo, antes de qualquer acórdão. A distribuição do
  tribunal e do órgão serve à fundamentação: ao invocar precedente, mostre que o caso se ajusta a ele; ao afastar,
  mostre a distinção ou a superação (CPC, art. 489, § 1º, V e VI). O trabalho sobre um processo (triagem, as citações
  das duas partes, o quadro do art. 489, quem revisa) é a skill `preparar-decisao`.

## Escreva como o tribunal escreve

- A busca é lexical: palavras, não sentidos. Use os termos da ementa, não a pergunta do cliente.
  Bom: `"plano de saúde" (negativa OR recusa) "home care"`. Ruim: uma frase de petição com doze palavras.
- Termos soltos são todos exigidos. `"frase"` exige a sequência; `OR`, `AND`, `-exclusão` e parênteses valem.
- Todas as palavras são exigidas, sempre: a busca nunca afrouxa para ou. Poucos resultados pedem menos termos ou `OR`.
  `ordem` é `relevancia` (padrão com consulta), `data` (a do julgamento, ou a da publicação quando a fonte só dá essa) ou
  `amostra` (sem consulta: uma amostra estável do recorte).
- Singular e plural irregulares não se juntam: `("dano moral" OR "danos morais")`,
  `(decisão OR decisões)`.
- Muitos resultados pedem frase, menos tribunais ou filtro (`tipo`, `processo`, `cita`, `periodo {de, ate}`). O `periodo`
  vale para a data do julgado; o `consultar_catalogo` diz o período de cada tribunal e o preenchimento de cada data. Período
  inteiro fora do que o tribunal serve, ou que começa antes dele, volta com um aviso em `avisos`: `total: 0` ali não prova que
  o julgado não existe. Poucos
  pedem menos termos, `OR` ou mais tribunais do ramo. O ramo não é filtro de `buscar_julgados`: serve para escolher as
  siglas. Paginar (`proximo_cursor`, até 500) quase nunca compensa: reformule. O cursor vence (`cursor_vencido`) se um
  tribunal foi recarregado: repita a busca.
- A busca olha a ementa ou, quando o julgado não tem ementa, o início do texto (o `trecho` diz de qual); o voto só se lê
  com `ler_julgado`.

## Leia focado

- `ler_julgado` sem `partes` traz abertura, ementa e dispositivo e a lista das `secoes` que o julgado tem. Basta para
  decidir se serve. Traz também `cita` (o que o julgado cita). `integral: false` no topo: a fonte só deu a ementa.
- Julgado que cita súmula ou tema: antes de citá-lo pela tese, veja o precedente em `consultar_precedentes` (a situação e
  as suspensões de hoje, como a fonte as publica).
- `ler_julgado` com `consulta` devolve até cinco passagens, cada uma com `parte` e `posicao`. Para ler em volta, `ler_julgado` com
  `posicao` (e `janela`, padrão 2000). `partes` (`relatorio`, `voto`, `voto_vencido`, `dispositivo`, `integra`) só quando precisar dos
  fatos ou da razão de decidir; texto longo vem em `pagina`.
- Fundamento adotado não é alegação de parte, transcrição de outro julgado nem voto vencido. A parte `voto_vencido`
  só existe onde o texto foi segmentado; sem ela, confira pelo contexto na `integra`.

## Busca pelo número

Com o número do processo (CNJ, ou sigla e número nos superiores: `"AREsp 2.004.684"`), `processo` dispensa a
consulta e traz todos os julgados daquele processo: a apelação, os embargos, o agravo interno. Use-o quando a peça, o
cliente ou um julgado lido cita outro pelo número. `cita` (`"REsp 1.234.567/SP"`) faz o caminho inverso: os
julgados que citam aquele.

## O peso de cada julgado

O mesmo processo gera julgados de peso muito diferente, e é o dispositivo que diz qual é qual. Leia-o antes de citar.

- **Mérito ou não conhecimento.** Nos superiores, boa parte dos agravos (AREsp, AIRR, ARE) e dos agravos internos
  não chega ao mérito: o tribunal não conhece porque a questão pediria reexame de prova ou de cláusula (Súmulas 7 e 5
  do STJ, 279 e 454 do STF, 126 do TST), falta prequestionamento ou o fundamento ficou sem ataque. Esse acórdão não
  diz que o tribunal concorda com a tese; quando muito, que ela não chegou a ser examinada. Não o cite como se tivesse
  decidido a questão.
- **Agravo interno que confirma a monocrática** vale o que a monocrática decidiu; procure o fundamento nela e no voto.
- **Embargos de declaração** quase nunca firmam tese: tratam de omissão, contradição ou erro material. Cite-os só
  quando o ponto foi decidido neles.
- **Repetitivo, repercussão geral, IRDR, IAC e embargos de divergência** uniformizam: pesam mais que o julgado comum
  de turma.
- Na citação, escreva a classe do julgado como o cabeçalho a dá ("AgInt no AREsp 2.004.684/SP"): é o que permite à
  outra parte e ao juiz ver o peso.

## O que vincula quem

- Vinculam todos os juízes e tribunais: súmula vinculante e controle concentrado do STF; tese de repercussão geral,
  de recurso repetitivo do STJ ou do TST, de IAC e de IRDR (CPC, art. 927, I a III); a do IRDR, no território do
  tribunal que a fixou.
- Devem ser observados: súmulas do STF em matéria constitucional e do STJ em matéria infraconstitucional e a orientação do plenário ou do órgão
  especial a que o juiz está vinculado (art. 927, IV e V). Súmulas e OJs do TST orientam a Justiça do Trabalho.
- Acórdão de turma ou câmara persuade; não vincula. Turma recursal não vincula a justiça comum; a TNU uniformiza nos
  juizados federais.
- Decisão monocrática (`tipo: monocratica`) pesa menos que o colegiado e não forma precedente.

## Duas mentes

Para peça ou fundamentação que vai ser entregue, separe quem escreve de quem confere. Se o host tiver subagentes,
use dois; se não, faça a revisão como uma passada separada, depois da minuta.

- **A primeira** segue o método e redige. Entrega a minuta e uma lista: para cada citação, id do Ives, tribunal,
  órgão, número, datas, a passagem lida e o que ela decide em uma linha.
- **A segunda** recebe só a minuta e a lista, não o raciocínio. Passa a lista por `conferir_citacoes`, lê cada passagem
  para ver se é fundamento adotado, se o julgado decidiu o mérito e se enfrenta a questão, faz uma busca pelo
  contrário e devolve só as divergências.

## Na conversa, a marca do Ives com link

Toda vez que a conversa mencionar um julgado, súmula, tema ou trecho que veio do Ives, logo depois vai
`([Ives](link))`: "o STJ admite o pedido superveniente (REsp 2.186.400/SP) ([Ives](https://…/j/…))". Assim quem lê
sabe a todo momento que aquilo veio do Ives e abre a fonte com um clique.

- O link do julgado é o campo `leitor` do `ler_julgado` (a página pública do julgado no site, que abre sem conta). Julgado que
  só apareceu na busca: `ler_julgado` antes de mencioná-lo (conta uma consulta, como toda chamada) e use o `leitor`. Tema ou súmula: a
  marca leva a `url_oficial` do item de `consultar_precedentes`; sem ela, cite sem a marca.
- **Nunca o id ou outro código** na conversa: a marca é só a palavra Ives, clicável.
- Lei, e o que não veio do Ives, não leva a marca; a lei lida em `ler_lei` se cita pelo dispositivo e pela redação ("art. 477, § 8º, da CLT, na redação da Lei 7.855/1989"), com o `url` do Planalto se o usuário pedir a fonte.
- **Só na conversa.** Peça, sentença, decisão e texto para o cliente não levam a marca nem o link: lá vale a forma
  forense da citação.

## Na entrega

Quando o pedido é a pesquisa em si, entregue uma nota em Markdown. Abra com a resposta direta à questão; depois, na
medida do necessário: a questão, o recorte (tribunais, período, data de corte) e as premissas; os fundamentos, com a
referência junto à afirmação que sustentam; os contrapontos e as distinções que podem mudar a conclusão; a conclusão
prática e o que depende de informação que falta. Atue pela parte, se houver uma, sem esconder o que a contraria.

- Separe o que foi lido do que só apareceu na busca; este não é autoridade conferida.
- Para cada citado: tribunal, órgão (do texto do julgado), número, datas de julgamento e de publicação quando houver,
  o link do Ives e o que decide, dizendo se decidiu o mérito. Não invente relator, endereço ou teor: o que o texto
  lido não diz não entra.
- Diga o que o acervo não cobre. Ausência na busca não prova ausência na jurisprudência.
- Toda chamada conta uma consulta; a que falha não conta. Em qualquer ferramenta, a página seguinte, o vazio, a mesma consulta
  repetida e a leitura de um julgado contam; não contam a chamada com erro (como a busca sem `tribunais`), a cota esgotada
  e a falha do servidor.
