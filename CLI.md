# CLI

## Objetivo
Criar projetos, validar templates, rodar specs e subir um servidor de desenvolvimento sem escrever boilerplate.

## Instalacao
```bash
luarocks make guaraci-scm-1.rockspec   # a partir do checkout, antes da primeira release
luarocks install guaraci              # depois da publicacao
```

O LuaRocks instala a biblioteca e o binario `guaraci`. A CLI nao se auto-atualiza: atualize pelo LuaRocks. O launcher detecta o checkout mesmo quando chamado por symlink (resolve o caminho real).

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
- preenche `REMOTE_ADDR` com o peer do socket (usado pelo rate-limit)
- limites do parser HTTP: leitura com teto duro de 8 KB por linha de request/header (`431`), `Transfer-Encoding: chunked` responde `501`, deadline de 15 s cobrindo linha de request, headers e body, e caracteres de controle removidos dos paths logados
- dotfiles em `public/` respondem `403`; caminhos recusados sao auditados como `route_path_refused`
- mantem os contadores de rate-limit no processo do servidor (`ratelimit_store.memory`)
- serve arquivos de `public/` **antes** dos middlewares e hooks da aplicacao: um arquivo estatico nao passa por auth/CSRF/rate-limit/security headers; caminhos recusados (dotfiles, traversal) sao auditados como `route_path_refused`
- roda com `env = "dev"`, expondo detalhes de erro; em producao os detalhes ficam ocultos
- avisa quando `--host` nao e loopback, porque isso expoe detalhes de erro na rede
- `--app` aponta para outro arquivo de entrada

## `guaraci dev --container`
```bash
guaraci dev --container
guaraci dev --container --port 3000
```

- exige Docker disponivel e `cgi-bin/app.cgi` no projeto
- cria `uploads/`, `logs/` e `public/` se nao existirem
- constroi a imagem `guaraci-dev` (Alpine + `lua5.4` + lighttpd com `mod_cgi`)
- publica em `127.0.0.1:<port>` por padrao; `--host` sobrescreve (com aviso, pois expoe detalhes de erro na rede)
- roda como o uid:gid do host, com `--cap-drop ALL` e `--security-opt no-new-privileges`; caminhos com `:` sao recusados (limitacao do `docker -v`)
- expoe a porta interna `8080` (o `Dockerfile.dev` tambem usa `EXPOSE 8080`) mapeada para `<host>:<port>`
- se o uid do host for `0`, o container roda como `65534:65534` com aviso e `uploads/`/`logs/` sao deixados world-writable
- monta o projeto em `/app` somente leitura, com volumes gravaveis em `/app/uploads` e `/app/logs`, o core em `/guaraci` somente leitura e uma configuracao lighttpd temporaria
- no lighttpd, o document root e `public/`: `app.lua`, `views/` e `hooks/` nunca sao servidos como arquivos; arquivos de `public/` existentes sao servidos direto e o restante vai para o CGI
- dotfiles em `public/` sao negados com `403` (mod_access), como no dev server
- como no dev server, estaticos de `public/` nao passam pelos middlewares e hooks da aplicacao
- define `GUARACI_ENV=dev`, `GUARACI_AUDIT_LOG=/app/logs/guaraci_audit.log`, `GUARACI_RATELIMIT_STORE=/app/logs/ratelimit.db` e `GUARACI_UPLOAD_DIR=/app/uploads` no container
- o scaffold gerado inclui `logs/` no `.gitignore`

## Referencias
- [[Instalacao]]
- [[Quickstart]]
- [[Operacao-e-Release]]
- `src/guaraci_cli/`
