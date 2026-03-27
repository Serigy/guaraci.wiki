# Roteamento e Hooks

## Roteamento (`router`)
- Normaliza path
- Bloqueia traversal (`..`)
- Rejeita NUL byte
- Resolve para `.nika`
- Retorna `404` seguro quando nao encontra

## Ciclo de hooks (`hooks`)
Estagios suportados:
- `before_request`
- `before_render`
- `after_request`

## Registro
```lua
local hooks = require("hooks")
hooks.register("before_request", function(req, res)
  -- return true para short-circuit
end, "auth_gate")
```

## Short-circuit
- Hook retornando `true` interrompe fluxo
- Aplica resposta defensiva (`401`/`403`) se necessario

## Hooks padrao
- `register_default_hooks()` carrega hook de security headers
- Carregamento idempotente

## Fluxo no `nika.handle_request`
1. `before_request`
2. resolve rota/template
3. `before_render`
4. parser + sandbox
5. `after_request`
