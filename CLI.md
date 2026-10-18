# CLI

## Objetivo
Criar projetos, validar templates, rodar specs e subir um servidor de desenvolvimento sem escrever boilerplate.

## Instalacao
```bash
luarocks make guaraci-scm-1.rockspec   # a partir do checkout, antes da primeira release
luarocks install guaraci              # depois da publicacao
```

O LuaRocks instala a biblioteca e o binario `guaraci`. A CLI nao se auto-atualiza: atualize pelo LuaRocks.

## Comandos

| Comando | Uso |
|---|---|
| `guaraci new <nome>` | cria um projeto novo |
| `guaraci check [--json] [--mode text] <arquivos>` | lint estatico de templates `.gc` |
| `guaraci test [dir]` | roda `spec/*_spec.lua` (fallback `tests/`) |
| `guaraci dev [--port N] [--host H] [--app arquivo] [--container]` | servidor de desenvolvimento |
| `guaraci version` | imprime a versao (ex.: `0.1.0`) |
| `guaraci help` | mostra o uso |

Codigos de saida: `0` sucesso, `1` achados/falhas, `2` erro de uso.

## `guaraci new`
```bash
guaraci new meu-app
cd meu-app
```

Arquivos gerados:
- `app.lua`: retorna a tabela `guaraci_options` e registra rotas explicitas com `guaraci.router().get(...)`; parametros chegam em `ctx.params`
- `views/index.gc`: template inicial
- `hooks/security_headers.lua`: copia do hook padrao, editavel
- `cgi-bin/app.cgi`: entrypoint CGI que usa `adapter_cgi.env_from_os()`
- `spec/index_spec.lua`: specs de exemplo
- `paseo.json`: scripts `dev` e `test`
- `Dockerfile.dev`: imagem Alpine com Lua 5.4 e lighttpd
- `.gitignore` e `README.md`

Exemplo de `app.lua`:

```lua
local guaraci = require("guaraci")

guaraci.router().get("/hello/:name", function(req, res, ctx)
    res.body = "<h1>Ola, " .. guaraci.escape_html(ctx.params.name) .. "!</h1>"
end)

return { templates_root = "views" }
```

## `guaraci check`
```bash
guaraci check views/index.gc
guaraci check --json views/*.gc
guaraci check --mode text views/email.gc
```

- valida sintaxe do template e do Lua compilado, sem executar codigo do template
- avisa sobre `<%= %>` dentro de `<script>`/`<style>` (bloqueado em modo `html`)
- `--mode text` desliga esses avisos de contexto
- `--json` emite **um objeto por arquivo**:

```json
{"file":"views/index.gc","diagnostics":[{"line":2,"col":9,"end_line":2,"severity":"warning","code":"blocked-context","message":"..."}]}
```

- achados = codigo de saida `1`; arquivos ilegiveis tambem contam como achado

## `guaraci test`
```bash
guaraci test
guaraci test spec
```

Procura `*_spec.lua` em `spec/` (ou `tests/` quando `spec/` nao existe), roda com o harness embutido e imprime `ALL SPECS PASSED` ou `TOTAL FAILURES`.

## `guaraci dev`
```bash
luarocks install luasocket
guaraci dev
guaraci dev --port 3000
```

- servidor HTTP com luasocket em `http://127.0.0.1:8080` por padrao
- recarrega `app.lua` a cada request e reseta rotas, middlewares, hooks e modelos
- serve arquivos de `public/` quando o diretorio existe (sem dotfiles nem traversal)
- roda com `env = "dev"`, expondo detalhes de erro; em producao os detalhes ficam ocultos
- `--app` aponta para outro arquivo de entrada

## `guaraci dev --container`
```bash
guaraci dev --container
guaraci dev --container --port 3000
```

- exige Docker disponivel e `cgi-bin/app.cgi` no projeto
- constroi a imagem `guaraci-dev` (Alpine + `lua5.4` + lighttpd com `mod_cgi`)
- monta o projeto em `/app`, o core em `/guaraci` (somente leitura) e uma configuracao lighttpd temporaria
- mapeia a porta `<port>:80`; acesse em `http://localhost:<port>/`
- define `GUARACI_ENV=dev` dentro do container

## Referencias
- [[Instalacao]]
- [[Quickstart]]
- [[Operacao-e-Release]]
- `src/guaraci_cli/`
