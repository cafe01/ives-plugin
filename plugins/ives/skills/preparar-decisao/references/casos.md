# Casos do gabinete

Os três primeiros processos são montados sobre precedentes reais do cadastro (cópias dos cadastros do STJ e do CNJ/BNP de 12/12/2026). As
partes e os fatos são inventados; os números, as teses e as datas são da fonte. A resposta do servidor no dia pode
ser outra: vale o que ele devolver, não o que está aqui. O quarto vem do uso real.

## 1. Tema com suspensão (triagem e quem revisa)

**O processo.** Ação de indenização por dano moral de ex-jogador de futebol contra editora de jogo eletrônico que
usou nome e características dele, em primeiro grau no TJSP. A contestação alega prescrição e *supressio*.

**As chamadas.**

```json
{"consulta": "ex-jogadores futebol imagens danos morais", "tribunais": ["TJSP", "STJ", "STF"]}
{"consulta": "jogos eletrônicos", "tribunais": ["TJSP"]}
```

Todas as palavras são exigidas, na questão e na tese: a primeira acha o tema do STJ; o IRDR do TJSP escreve a questão
de outro jeito ("jogos eletrônicos"), e só a segunda o acha.

**O que o cadastro dá.**

- **Tema 1.289/STJ**, repetitivo, `situacao_fonte` "Afetado" (sem data da situação), `datas.afetacao` 05/11/2024, sem
  tese. Questão: a competência, a prescrição, a *supressio* e o dano nas ações de ex-jogadores pelo uso indevido da
  imagem. Suspensão `nacional` com início em 05/11/2024, `fim` nulo (sem ato de fim), alcance: "em primeiro e segundo
  graus, a tramitação dos processos, individuais ou coletivos, que versem sobre a mesma matéria [...]". Processos:
  REsp 2112558 com `papel` `caso_lider` e seis representativos.
- **IRDR 45/TJSP** (pelo BNP), `situacao_fonte` "Mérito julgado", com suspensão `estado` desde 01/06/2021, alcance
  "Somente âmbito do tribunal", `fim` nulo: a fonte não publica o fim, o que não quer dizer que a suspensão vigore.

**A entrega.** Primeiro o aviso: o texto do alcance do Tema 1.289 menciona o primeiro grau e a matéria das questões da
contestação. O ato e a `url_oficial` vão junto, e a pergunta "sobrestar?" vai ao juiz. Depois, o IRDR 45/TJSP, com a
suspensão local como a fonte a dá e a tese.

**Quem revisa.** A câmara de direito privado que o gabinete indicar: `buscar_julgados` com `limite: 0`, `tribunais: ["TJSP"]`,
`graus: ["segundo_grau"]` e `aplica: ["Tema 1.289/STJ", "IRDR 45/TJSP"]`. Saem os números por ano; dos julgados lidos, os
da câmara (o texto diz quem julgou) dão duas ou três ementas, sem prever o resultado.

**Contraste de alcance.** O Tema 1.116/STJ (consignado de pessoa analfabeta) também tem suspensão nacional, mas o
alcance é "dos recursos especiais e agravos em recurso especial". Num processo em primeiro grau, o relatório transcreve
esse texto e não diz que o processo está suspenso, nem que não está.

## 2. Uma citação adulterada de cada parte (conferência)

**O processo.** Exibição de documentos contra banco, sob o CPC/2015.

**A inicial** transcreve o Tema 1.000/STJ: "poderá o juiz determinar sua exibição sob pena de multa".

```json
{"referencias": ["Tema 1.000/STJ", "Súmula 372/STJ"]}
```

- **A tese no cadastro:** "[...] poderá o juiz, após tentativa de busca e apreensão ou outra medida coercitiva,
  determinar sua exibição sob pena de multa [...]". Lado a lado com a `tese`, o trecho da inicial suprime a condição
  sem reticências. Diverge.
- **A situação:** `situacao_fonte` "Trânsito em Julgado"; `datas.julgamento` 26/05/2021; `datas.transito` nulo (os dados
  abertos do STJ não o datam). A suspensão nacional de 06/11/2018 vem com `fim` nulo: a fonte não publica o fim. Vai no
  relatório como fato, sem dizer se a suspensão acabou.

**A contestação** cita "REsp 1.763.462/MG, Rel. Min. Nancy Andrighi, Terceira Turma, j. 09/06/2021".

```json
{"citacoes": [{"tribunal": "STJ", "processo": "REsp 1.763.462/MG", "relator": "Nancy Andrighi",
  "orgao": "Terceira Turma", "data_julgamento": "2021-06-09"}]}
```

- O cadastro dá o REsp 1763462 como `caso_lider` do Tema 1.000/STJ. Com o acórdão no acervo, o relator citado não
  está no texto (`nao_verificavel`) e o órgão não se confere: `ler_julgado` mostra no texto o relator e a Segunda
  Seção, e a divergência se aponta com a passagem lida. Sem ele, `nao_encontrado`; o processo ser caso-líder de um
  repetitivo já mostra que não é julgado comum de turma.
- A Súmula 372/STJ, que a contestação também invoca, vem com o enunciado e sem marca de situação ("Na ação de exibição
  de documentos, não cabe a aplicação de multa cominatória"). Ela segue para o quadro do art. 489: o Tema 1.000 trata
  da exibição sob o CPC/2015.

**A entrega.** Dois relatórios, um por peça, cada um com a sua divergência em primeiro lugar. Nenhum adjetivo sobre a
parte.

## 3. Súmula e julgado comum não enfrentados (quadro do art. 489)

**O processo.** Correntista contra banco, pela retenção do salário na conta para pagar mútuo comum. A inicial invoca
a Súmula 603/STJ; o banco invoca o REsp 1.555.722/SP. A minuta julga procedente com base no CDC e não menciona nenhum
dos dois.

**As chamadas.** `consultar_precedentes` com `{"referencias": ["Súmula 603/STJ"]}`; `conferir_citacoes` com
`{"citacoes": [{"tribunal": "STJ", "processo": "REsp 1.555.722/SP"}]}`, que lista os julgados do processo; `ler_julgado` do
acórdão de mérito.

**O quadro.**

| Invocado | Por quem | O que a parte tira dele | Situação | Na minuta |
|---|---|---|---|---|
| Súmula 603/STJ | autor | vedada a retenção do salário para pagar mútuo comum | `situacao_fonte` "SÚMULA CANCELADA", desde 27/08/2018 (o DJe); o cancelamento pela Segunda Seção, no julgamento do REsp 1.555.722/SP, se lê no acórdão | não enfrenta |
| REsp 1.555.722/SP | réu | o que a ementa lida disser | julgado comum, Segunda Seção; ementa, datas e dispositivo pelo `ler_julgado` | não enfrenta |

O julgado do banco é o que cancelou a súmula do autor. O quadro os põe lado a lado, com a passagem do voto que
fundamenta o cancelamento. Seguir a súmula exigiria enfrentar o cancelamento, e afastar o julgado exigiria a
distinção. Escrever isso é do juiz.

## 4. Suspensão alegada além do alcance e o valor do dano moral (juizado)

Do uso real (TJES, 05/12/2026), com partes omitidas; os números de precedente e de acórdão são da fonte.

**O processo.** Juizado especial cível. Atraso operacional no primeiro trecho de voo doméstico, perda da conexão,
pernoite e chegada ao destino turístico com cerca de 23 horas de atraso. A companhia pede suspensão pelo Tema 1.417/STF
e diz que o Tema 1.396/STJ determinou "a suspensão nacional dos processos". A força maior alegada (meteorologia) é de
outro trecho, posterior à perda da conexão.

**A triagem.** `consultar_precedentes` com `{"referencias": ["Tema 1.396/STJ", "Tema 1.417/STF"]}`. O alcance do 1.396 é "recursos
especiais ou agravos em recursos especiais em segunda instância e/ou no STJ": diverge do que a parte disse. O do 1.417
vem genérico (art. 1.035, § 5º). `buscar_julgados` nas turmas recursais com `"Tema 1.417" suspensão` e `ler_julgado` com `consulta`
achou a delimitação que elas aplicam: a suspensão alcança os casos de caso fortuito ou força maior (por exemplo,
5000800-86.2026.8.08.0048, 4ª Turma Recursal, j. 13/10/2026). Com a cronologia, o fato gerador é operacional. O juiz
decide.

**O valor.** Ementas lidas nas turmas recursais, 2026: R$ 5.000 (17 h, perda de conexão e pernoite, 3ª TR); R$ 5.000
(10 h 25, pernoite, 4ª TR); R$ 7.000 (12 h, assistência não comprovada, 1ª TR); R$ 10.000 (24 h e um dia de turismo
perdido, 4ª TR). Agrava: cerca de 23 h e o primeiro dia de uma viagem comemorativa. Atenua: hotel fornecido, voo direto,
um dia em sete. Faixa de R$ 6 a 8 mil; sugerido R$ 7 mil. A juíza pediu o valor antes da minuta.
