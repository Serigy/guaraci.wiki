# Roteamento e Hooks

## Visao geral
Guaraci opera com dois fluxos coexistentes:
- fluxo legado (`router.lua`) para resolucao de templates por arquivo
- fluxo explicito (`router_v2.lua`) para rotas HTTP por metodo

Essa dualidade existe para migracao progressiva e controlada.

## Roteamento legado (`router`)
Controles de seguranca mantidos:
- normalizacao de path
- bloqueio de traversal (`..`)
- rejeicao de NUL byte
- fallback seguro para `404`

## Router explicito (`router_v2`)
Capacidades principais:
- binding por metodo (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`)
- parametros com `:nome`
- suporte a trecho regex via `{...}`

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

## Route groups
Use `guaraci.group(prefix)` para organizar dominios de API:

```lua
local api = guaraci.group("/api/v1")

api.get("/orders/:id", function(req, res)
  return res.json({ order_id = req.params.id }, 200)
end)
```

## Hooks e middleware chain
Estagios suportados no pipeline:
- `before_request`
- `before_render`
- `after_request`

Registro de hook:
```lua
local hooks = require("hooks")
hooks.register("before_request", function(req, res)
  -- return true para short-circuit
end, "auth_gate")
```

Registro de middleware global com prioridade:

```lua
local guaraci = require("guaraci")

guaraci.use(function(req, res)
  if not req.headers["Authorization"] then
    res.status = 401
    return true
  end
end, "auth_guard", 20)
```

## Semantica de short-circuit
- Retornar `true` encerra o fluxo.
- O middleware/hook que bloqueia deve definir `res.status`, headers e body.
- Esse padrao evita side effects apos falha de seguranca.

## Decisoes tecnicas
1. Metodo HTTP explicito para reduzir ambiguidades.
2. Parametros de rota em contrato formal (`req.params`).
3. Prioridade de middleware para ordem deterministica.
4. Compatibilidade com hooks legados para migracao gradual.

## Praticas corretas
- Aplicar autenticacao/autorizacao no `before_request`.
- Reservar `before_render` para enriquecimento de contexto de view.
- Manter `after_request` para telemetria e limpeza, sem alterar regra de negocio.
- Nomear middlewares de forma estavel para debug.

## Erros comuns
- Esquecer metodo HTTP e registrar somente path.
- Misturar validacao de payload com logica de persistencia no mesmo bloco sem etapa de bind.
- Fazer short-circuit sem payload de erro consistente.

## Fluxo resumido em `handle_request`
1. `before_request`
2. resolucao de rota/template
3. `before_render`
4. parser + sandbox
5. `after_request`

## Referencia de migracao
Para migrar do modo legado para router explicito: [[Migracao-FS-para-Router-Explicito]]
