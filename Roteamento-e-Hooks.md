# Roteamento e Hooks

## Visao geral
O Guaraci tem dois roteadores e um pipeline de middlewares/hooks:
- roteador de file-system (`router`): resolve um path para um template `.gc`
- roteador explicito (`router_v2`): rotas HTTP por metodo, com `:param` e grupos
- `middleware_chain`: cadeia global com prioridade
- `hooks`: estagios legados (`before_request`, `before_render`, `after_request`)

## Ordem de despacho

A partir desta versao, `handle_request` executa:

1. cadeia global de middlewares (`middleware_chain`, estagio `before_request`, prioridade decrescente)
2. `router_v2.match(method, path)`
3. fallback para o roteador de file-system (`router.resolve_or_404`) quando nenhuma rota explicita casa

Se uma rota explicita casa, o handler recebe `(req, res, context)` e devolve a resposta. Se nao casa, o fluxo de template continua com `before_render`, `parser.compile`, `sandbox.render_template` e `after_request`.

Antes desta versao, apenas o roteador de file-system era despachado; `router_v2`, grupos e `middleware_chain` ficavam registrados sem executar.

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
- parametros extraidos em `req.params`
- nome de rota para debug (`router.debug_routes()`)

Exemplo:

```lua
local guaraci = require("guaraci")
local router = guaraci.router()

router.get("/users/:id", function(req, res)
  return res.json({ id = req.params.id }, 200)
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

api.get("/orders/:id", function(req, res)
  return res.json({ order_id = req.params.id }, 200)
end)
```

- o prefixo e normalizado (barra inicial, sem barra final)
- `group.use(fn, name, priority)` guarda middlewares no escopo do grupo
- `group.get_middlewares()`, `group.get_routes()`, `group.info()` expoem o estado
- `route_group.subgroup(parent, sub_prefix)` compoe prefixos
- hoje o pipeline executa apenas a cadeia global; middlewares de grupo ainda nao sao executados automaticamente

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
- retornar `true` encerra o estagio (`before_request` e `before_render`); `after_request` ignora o short-circuit
- retornar uma tabela substitui o contexto corrente
- erro em middleware propaga a falha (`middleware_error`) e nao executa os seguintes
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
- Se o hook nao definir `res.status`, o padrao e `403`; o body padrao e `<h1>403 Forbidden</h1>` (ou `<h1>401 Unauthorized</h1>` para 401).
- O hook que bloqueia deve definir `res.status`, headers e body.
- Erro em hook gera `500` com `hook_error` e body `Erro interno.`.

### Hooks padrao e security headers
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
3. hooks `before_request`
4. cadeia global de middlewares (`before_request`)
5. `router_v2.match` -> handler, ou fallback de file-system
6. hooks `before_render` e `parser` + `sandbox` (fluxo de template)
7. hooks `after_request` e cleanup de uploads

## Decisoes tecnicas
1. Metodo HTTP explicito para reduzir ambiguidades.
2. Parametros de rota em contrato formal (`req.params`).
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
