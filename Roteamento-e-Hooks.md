# Roteamento e Hooks

## Visao geral
O Guaraci tem dois roteadores e um pipeline de middlewares/hooks:
- roteador de file-system (`router`): resolve um path para um template `.gc`
- roteador explicito (`router_v2`): rotas HTTP por metodo, com `:param` e grupos
- `middleware_chain`: cadeia global com prioridade
- `hooks`: estagios legados (`before_request`, `before_render`, `after_request`)

## Ordem de despacho

A partir desta versao, `handle_request` executa:

1. hooks `before_request` e cadeia global de middlewares (`middleware_chain`, estagio `before_request`, prioridade decrescente)
2. `router_v2.match(method, path)`, apenas para caminhos seguros
3. se uma rota explicita casar, os middlewares do grupo rodam e depois o handler recebe `(req, res, context)`
4. se nenhuma rota casar, fallback para o roteador de file-system (`router.resolve_or_404`)

Rotas explicitas recusam caminhos com `..`, barra invertida ou NUL, inclusive quando percent-encoded; esses caminhos nao casam, seguem para o fallback/`404` e geram o evento de auditoria `route_path_refused`. O fluxo de template continua com `before_render`, `parser.compile`, `sandbox.render_template` e `after_request`; a cadeia e os hooks `after_request` rodam tambem para rotas explicitas.

## Roteamento de file-system (`router`)
Controles de seguranca mantidos:
- normalizacao de path e decodificacao de URL
- bloqueio de traversal (`..`)
- rejeicao de NUL byte
- sufixo `.gc` (ou `index.gc` para diretorios)
- `404` seguro quando a resolucao falha (`route_not_found` / `route_invalid_path`)

## Router explicito (`router_v2`)
Capacidades principais:
- binding por metodo (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`)
- parametros com `:nome`, compilados para `([^/]+)`
- trecho de padrao Lua entre chaves, por exemplo `/articles/{[0-9]+}`
- parametros extraidos em `ctx.params`, o terceiro argumento do handler
- nome de rota para debug (`router.debug_routes()`)

Exemplo:

```lua
local guaraci = require("guaraci")
local router = guaraci.router()

router.get("/users/:id", function(req, res, ctx)
  return res.json({ id = ctx.params.id }, 200)
end)

router.post("/users", function(req, res)
  return res.json({ ok = true }, 201)
end)
```

`router.register(method, pattern, handler, name)` e a base; `get`, `post`, `put`, `patch`, `delete` e `head` sao atalhos.

## Route groups
Use `guaraci.group(prefix)` para organizar dominios de API:

```lua
local api = guaraci.group("/api/v1")

api.get("/orders/:id", function(req, res, ctx)
  return res.json({ order_id = ctx.params.id }, 200)
end)
```

- o prefixo e normalizado (barra inicial, sem barra final)
- `group.use(fn, name, priority)` registra middlewares no escopo do grupo
- o wrapper do grupo executa esses middlewares antes do handler, em prioridade decrescente e depois por nome; `true` faz short-circuit e pula o handler
- short-circuit sem status/body definidos vira `403` (fail-closed); cada middleware de grupo roda sob `pcall` e um erro e auditado como `group_middleware_error`
- `group.get_middlewares()`, `group.get_routes()`, `group.info()` expoem o estado
- `route_group.subgroup(parent, sub_prefix)` compoe prefixos

## Middleware chain
Estagios suportados:
- `before_request`
- `before_render`
- `after_request`

Registro global com prioridade (maior executa primeiro; padrao 50):

```lua
local guaraci = require("guaraci")

guaraci.use(function(req, res)
  if not req.headers["Authorization"] then
    res.status = 401
    res.body = "Unauthorized"
    return true
  end
end, "auth_guard", 20)
```

Semantica:
- hooks `before_request` rodam **antes** do middleware global: um stop de hook pula todo o middleware, mesmo o de prioridade maior
- retornar `true` encerra o estagio (`before_request` e `before_render`); `after_request` ignora o short-circuit
- o middleware que faz short-circuit deve definir `res.status` e `res.body`; para corpo vazio intencional (health check) use `204`, pois o `200` vazio padrao vira `403` (fail-closed)
- short-circuits globais ainda executam os hooks `after_request`, entao security headers aparecem em `403`/`429`
- retornar uma tabela substitui o contexto corrente
- erro em middleware global propaga a falha (`middleware_error`) e nao executa os seguintes; erro em middleware de grupo e auditado como `group_middleware_error`
- `middleware_chain.get_middleware_list(stage)` e `guaraci.debug_middlewares()` mostram a ordem efetiva
- `middleware_chain.run_legacy` delega para `hooks.run_stage`

## Hooks
Hooks continuam disponiveis para o fluxo de template e para codigo legado.

```lua
local hooks = require("hooks")

hooks.register("before_request", function(req, res)
  -- return true para short-circuit
  return false
end, "auth_gate")
```

API:
- `hooks.register(stage, fn, name)` -> `true` ou `nil, err` (`invalid_stage`, `hook_must_be_function`)
- `hooks.list(stage)`, `hooks.clear(stage)`, `hooks.clear()`
- `hooks.run_stage(stage, req, res, context)` -> `(parou, motivo)`, com motivo `short_circuit`, `hook_error` ou `invalid_stage`

### Semantica de short-circuit
- Retornar `true` encerra o estagio.
- Se o hook deixar status `200` e corpo vazio, a resposta vira `403` (fail-closed); se o hook nao definir `res.status`, o padrao e `403` e o body padrao e `<h1>403 Forbidden</h1>` (ou `<h1>401 Unauthorized</h1>` para 401).
- Um stop de hook em `before_request` ou `before_render` tambem executa os hooks `after_request`, entao os security headers aparecem na resposta de bloqueio.
- O hook que bloqueia deve definir `res.status`, headers e body.
- Erro em hook: `run_stage` marca a resposta como `500` e retorna `hook_error`; dentro de `handle_request` o handler de erro reescreve o body com o codigo `hook_error`.

### Hooks padrao e security headers
Os hooks de `after_request` (security headers) rodam em **toda** resposta — sucesso, `404`, `500`, erro de upload e qualquer short-circuit/stop de hook — e nao podem ser interrompidos: um hook de `after_request` que retorna `true` nao corta os seguintes, e falha de hook/middleware anterior ainda permite que os headers sejam aplicados.

`hooks.register_default_hooks(opts)` registra o hook de headers no estagio `after_request`:

```lua
hooks.register_default_hooks({
  security_headers_path = "hooks/security_headers.lua"
})
```

- o caminho padrao e `hooks/security_headers.lua`, resolvido **relativo ao diretorio de trabalho do processo**
- o carregamento usa `dofile`; o arquivo deve retornar uma funcao
- falha de carregamento retorna `nil, "default_hook_load_error"` e o request termina em `500`
- `handle_request` chama esse registro automaticamente, salvo com `auto_register_default_hooks = false`
- o hook e carregado uma unica vez por processo (`defaults_loaded`); `hooks.clear()` reseta

A partir desta versao, quando o arquivo nao existir no caminho configurado, o core tenta `require("hooks.security_headers")` como fallback, para funcionar tambem em projetos instalados via LuaRocks sem o diretorio `hooks/` no cwd.

O hook padrao injeta:
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- `Content-Security-Policy: default-src 'self'`

## Fluxo resumido em `handle_request`

1. registro dos hooks padrao (quando habilitado)
2. validacao de `upload_error`
3. hooks `before_request` e cadeia global de middlewares (`before_request`)
4. `router_v2.match` -> middlewares do grupo -> handler, ou fallback de file-system
5. hooks `before_render`, cadeia `before_render`, `parser` + `sandbox` (fluxo de template)
6. cadeia `after_request`, hooks `after_request` e cleanup de uploads

## Decisoes tecnicas
1. Metodo HTTP explicito para reduzir ambiguidades.
2. Parametros de rota em contrato formal (`ctx.params`).
3. Prioridade de middleware para ordem deterministica.
4. Fallback de file-system preservado para migracao gradual.

## Praticas corretas
- Aplicar autenticacao/autorizacao no `before_request`.
- Reservar `before_render` para enriquecimento de contexto de view.
- Manter `after_request` para telemetria e limpeza, sem alterar regra de negocio.
- Nomear middlewares e hooks de forma estavel para debug.
- Fixar `security_headers_path` (ou empacotar `hooks/security_headers.lua`) em deploys fora do repositorio.

## Erros comuns
- Esquecer metodo HTTP e registrar somente path.
- Misturar validacao de payload com logica de persistencia no mesmo bloco sem etapa de bind.
- Fazer short-circuit sem payload de erro consistente.
- Rodar o processo fora da raiz do projeto sem ajustar `security_headers_path`.

## Referencia de migracao
Para migrar do modo legado para router explicito: [[Migracao-FS-para-Router-Explicito]]
