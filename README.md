# Ives Plugin

Plugin `ives`: a conexão ao MCP do Ives e as skills para pesquisar jurisprudência brasileira, ler os fundamentos e
conferir as citações, para o advogado e para o gabinete. Claude e ChatGPT/Codex usam o mesmo conteúdo; os manifestos atendem a cada formato.

## Versão 0.12.0-dev: o nome Ives (175)

O produto passa a se chamar Ives. O repositório é `cafe01/ives-plugin`, o marketplace e o plugin se chamam `ives`, o
servidor MCP declarado é `ives`, em `https://ives.ia.br/mcp`, e a skill `conectar-lexdb` passa a `conectar-ives`. As
skills falam em Ives e a marca na conversa é `([Ives](link))`.

Os precedentes na superfície nova (camada 2 do Ives): `consultar_precedentes` recebe `referencias` (até 20, com o
tribunal) ou `consulta` (questão e tese, com `tribunais`), e cada item traz `status` (`achou` ou `nao_consta_no_cadastro`
com `cadastro_em`), a situação e as datas literais da fonte, as suspensões (`fim` nulo é sem ato de fim, não vigência) e
os processos com chave, rótulo e papel. Saíram a situação normalizada, as relações, `aplicacoes` e `citado_por`, os
precedentes no topo de `buscar_julgados` e em `ler_julgado`, e a conferência de súmula e tema em `conferir_citacoes`:
as skills falam só do que existe. Vai ao ar junto com o servidor.

## Versão 0.11.0-dev: a legislação federal (172)

Duas ferramentas novas, `ler_lei` e `buscar_leis`, e a forma `lei` em `conferir_citacoes`. As skills ensinam a consultar a
lei pelo nome (até 10 referências por chamada; `ver: sumario`, `entorno` ou `historico`), a pedir a redação da data do fato,
a tratar `incerta` como as redações possíveis e não como uma escolhida, a ler `sem_revogacao_expressa` como "nenhum ato da
fonte a revoga" (revogação tácita e inconstitucionalidade não estão marcadas; os "vide ADI" vêm em notas), a passar da
lei aos julgados por `aplicacoes` e `filtros.aplica` e a conferir a lei citada numa peça
(`esta`, `com_diferencas`, `esta_em_outra_redacao`, `esta_em_outro_dispositivo`, `nao_esta`). Etapa 1: só a legislação federal.
Esta versão vai ao ar junto com o servidor; contra um servidor antigo, as ferramentas novas não existem.

## Versão 0.10.0-dev: os nomes novos e a contagem (172)

As cinco ferramentas passam a se chamar `consultar_catalogo` (era `catalogo`), `buscar_julgados` (`buscar`),
`ler_julgado` (`ler`), `consultar_precedentes` (`precedentes`) e `conferir_citacoes` (`conferir`), e as skills
ensinam os nomes novos. Toda chamada que responde conta uma consulta, em qualquer ferramenta; a que falha não conta.
Esta versão vai ao ar junto com o servidor: contra um servidor antigo, as chamadas não acham as ferramentas.

## Versão 0.9.0-dev: o gabinete pelo uso real

As skills aprendidas com a primeira juíza usuária (dois julgamentos simulados em 05/12/2026, cível comum e juizado):
o `preparar-decisao` dá prognóstico e minuta quando o gabinete pede, calcula o valor do dano moral pelo método bifásico
sobre a faixa do órgão revisor, entrega o mérito por item, separa a causa do dano da excludente alegada, lê a delimitação
de suspensão no órgão revisor e escreve o dispositivo no formato do gabinete. O `entender-caso` indexa o PDF do PJe e lê
como imagem as páginas escaneadas decisivas. O `pesquisar-jurisprudencia` ganha a regra de sigilo do processo e a
cobertura por data de publicação, para que citação antiga e verdadeira não pareça falsa. Ferramentas e servidor sem
mudança de contrato.

## Versão 0.8.0-dev: precedentes e o gabinete

Esta versão acompanha a 167 do LexDB: o cadastro de precedentes qualificados (súmulas e temas com situação oficial e
suspensões), as remissões nos acórdãos e o gabinete como cliente. São cinco ferramentas: `catalogo`, `precedentes`,
`buscar`, `ler` e `conferir`. O servidor registra as chamadas e o painel da conta mostra o histórico.

O MCP declarado em [`plugins/ives/.mcp.json`](plugins/ives/.mcp.json) é o servidor público,
`https://ives.ia.br/mcp`. Para o servidor local do compose, use `npm run prepare:local -- http://127.0.0.1:4192/mcp`.
O plugin não instala servidor, banco ou mineração.

## O que é instalado

O servidor entrega fatos; as skills ensinam o ofício. Além do método de pesquisa, o plugin traz o trabalho do advogado
sobre o caso e a peça e, desde a 0.8.0-dev, o do gabinete sobre a decisão.

- **`conectar-ives`**: autorizar a conta pelo fluxo do host, conferir o catálogo e começar.
- **`pesquisar-jurisprudencia`**: o método de pesquisa (delimitar, começar pelo vinculante, ver a distribuição, escrever
  como o tribunal escreve, ler focado, procurar o contrário, conferir, citar pouco e forte, saber o que vincula quem,
  parar), as variantes do advogado e do juiz, o fluxo com duas mentes e a nota de pesquisa.
- **`conferir-citacoes`**: cada julgado citado numa peça, própria ou alheia, contra o acervo: confere, diverge, não
  encontrado ou fora da cobertura. Nunca "inexistente".
- **`entender-caso`**: os documentos do caso reconstruídos em cronologia, posições, provas, decisões, controvérsias e
  lacunas, cada afirmação com a referência que a reencontra.
- **`produzir-peca`**: a minuta do ato pedido, pela parte, com as provas do caso, a jurisprudência lida e conferida, e
  as três conferências (provas, citações, pedidos) antes de entregar.
- **`preparar-decisao`**: o trabalho do gabinete sobre um processo: triagem do que vincula e da suspensão por tema
  afetado, conferência das citações das duas partes, o quadro do art. 489, § 1º, VI e quem revisa. As peças ficam no
  agente; ao servidor vão só citações estruturadas e termos de busca. Entrega o quadro, não a decisão.
- **`explicar-ao-cliente`**: o caso em linguagem comum, fiel aos documentos, sem prometer resultado, com as referências
  à parte para a advogada.
- **MCP `ives`**: `consultar_catalogo`, `consultar_precedentes`, `buscar_julgados`, `ler_julgado`, `conferir_citacoes`, `ler_lei` e `buscar_leis`.

O pacote não traz chave, token ou credencial. O acesso é por OAuth do host ou, no desenvolvimento local, por uma chave
`ives_sk_` que o próprio usuário põe na configuração do host. O plugin não assina plano pelo usuário.

## Instalar no Claude Code

```sh
claude plugin marketplace add cafe01/ives-plugin
claude plugin install ives@ives
claude mcp login plugin:ives:ives
```

No Claude Code interativo, o mesmo é `/plugin marketplace add cafe01/ives-plugin` e `/plugin install ives@ives`.
Para o checkout local, use o caminho absoluto no lugar de `cafe01/ives-plugin`. As skills aparecem como
`/ives:<nome>`, por exemplo `/ives:conferir-citacoes`.

## Instalar no Codex

```sh
codex plugin marketplace add cafe01/ives-plugin
codex plugin add ives@ives
```

Abra uma nova sessão depois de instalar.

## Desenvolvimento

Sem dependências de execução. Com Node:

```sh
npm test
claude plugin validate --strict .
claude plugin validate --strict plugins/ives
```

- `npm run configure -- URL` muda o destino declarado. Aceita HTTPS público ou loopback (`http://127.0.0.1:PORTA/mcp`);
  recusa credenciais, query, fragmento e HTTP fora de loopback.
- `npm run prepare:local -- http://127.0.0.1:PORTA/mcp` gera em `.build/local-marketplace` uma cópia com outra porta,
  sem mexer no destino versionado. Não edite a cópia gerada.
- Ao trocar a origem do servidor, refaça a autorização. A origem da URL do plugin deve ser a mesma que o servidor
  anuncia nos metadados OAuth.

[VALIDATION.md](VALIDATION.md) guarda o que cada versão anterior demonstrou. O desenho do servidor e o método medido
ficam no repositório privado do portfólio, em `LexDB/`.
