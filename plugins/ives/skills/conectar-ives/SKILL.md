---
name: conectar-ives
description: Conecte a conta Ives e confira o acesso ao MCP quando o usuário pedir para começar a usar o Ives ou resolver uma conexão sem autorização. A instalação do plugin já fornece o endereço do servidor.
---

# Começar com o Ives

O plugin declara o servidor MCP `ives`; o host dá o prefixo das ferramentas. Não peça ao usuário outro conector se o
plugin já está instalado.

## Conectar

- Chame `consultar_catalogo` para conferir o acesso. Se o host pedir autorização, siga o fluxo OAuth dele: o usuário entra na
  conta Ives no navegador e aprova o acesso. No Claude Code, o usuário roda `/mcp` ou
  `claude mcp login plugin:ives:ives`.
- **Nunca manipule credenciais.** Não peça senha, token, código ou chave na conversa, não leia nem escreva arquivos
  de credencial e não copie chave para arquivo do plugin. Se o usuário colar uma chave, diga para revogá-la em
  `/conta` e criar outra.
- Não declare a conexão feita sem uma chamada bem-sucedida.

## Desenvolvimento local

Nesta versão o servidor roda na máquina, em `http://127.0.0.1:<porta>/mcp` (a do compose é 4192). Há dois caminhos,
ambos feitos pelo usuário:

- **OAuth local**: o mesmo fluxo acima, contra o servidor local.
- **Chave de API** `ives_sk_…`, criada em `/conta` do servidor local e posta pelo próprio usuário na configuração do
  host como `Authorization: Bearer`, fora da conversa.

Se a chamada falhar por rede, o servidor não está rodando ou a porta é outra: diga isso. Erro de rede não se resolve
criando conta, trocando chave ou assinando plano.

## Conferir a superfície

As ferramentas são `consultar_catalogo`, `consultar_precedentes`, `buscar_julgados`, `ler_julgado`, `conferir_citacoes`, `ler_lei`, `buscar_leis` e `carregar_metodo`. Se o host anunciar os nomes antigos (`catalogo`, `buscar`, `ler`, `conferir`, `precedentes`) ou outras (`pesquisa`,
`historico`) ou outra assinatura, o plugin ou o servidor está desatualizado: oriente atualizar e recarregar o host;
não adapte chamadas a um contrato antigo.

## Depois do catálogo

Diga que a conexão funciona, quantos tribunais o acervo cobre, e ofereça começar pela questão do usuário com a skill
`pesquisar-jurisprudencia`. Num teste, faça uma busca simples num tribunal coberto e leia um resultado; se vier vazio,
diga que veio vazio. Não invente resultado.

## Cota

Toda chamada conta uma consulta; a que falha não conta. Em qualquer ferramenta contam a página seguinte por cursor, o
resultado vazio, a mesma consulta repetida, `ler_julgado`, `ler_lei`, `buscar_leis` e `consultar_catalogo`. Com a cota esgotada, o servidor recusa com `cota_esgotada` e o link de planos:
mostre o link e deixe a decisão com o usuário. Não contorne com outra conta nem com repetição automática.
