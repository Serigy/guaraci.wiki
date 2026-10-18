# Auditoria e Hooks

## Objetivo
Registrar eventos de seguranca e erro em JSONL, com redacao de segredos, e estender o pipeline por hooks.

## Auditoria (`guaraci_audit`)
```lua
local audit = require("guaraci_audit")

audit.set_log_path("/var/log/guaraci/audit.log")
audit.log_security("csrf_validation_failed", { method = "POST" })
audit.log_error("template_render_error", { path = "views/index.gc" })
```

Evento gravado (uma linha JSON):

```json
{
  "timestamp": "2026-10-18T20:00:00Z",
  "level": "security",
  "message": "csrf_validation_failed",
  "context": { "method": "POST" }
}
```

- caminho padrao: a variavel de ambiente `GUARACI_AUDIT_LOG`; sem ela, `guaraci_audit.log` no diretorio de trabalho
- escrita em modo append; falha de escrita nao interrompe o request e gera **um** aviso em `stderr` por processo (`guaraci: WARNING: cannot write audit log ...`)
- `log_error` e `log_security` sao as duas entradas publicas, alem de `set_log_path`

### Redacao de segredos
Chaves sensiveis sao substituidas por `<redacted>` em qualquer nivel:
`password`, `passwd`, `pwd`, `token`, `access_token`, `refresh_token`, `authorization`, `cookie`, `secret`, `api_key`, `apikey`.

Outros limites:
- profundidade maxima 6 (`<max-depth>`)
- funcoes, threads e userdata viram `<function>`, `<thread>`, `<userdata>`
- ciclos viram `<cycle>`
- todo byte de controle e escapado no JSONL como `\b`, `\f`, `\n`, `\r`, `\t` ou `\u00XX`

### Pontos que ja auditam
- falha de hook (`Hook falhou durante execucao`)
- short-circuit de hook (`Hook aplicou short-circuit`)
- CSRF bloqueado (`csrf_validation_failed`)
- CORS bloqueado (`cors_origin_blocked`)
- rate-limit excedido (`rate_limit_exceeded`)
- upload bloqueado (`file_upload_blocked`)
- path de rota recusado (`route_path_refused`)
- erro em middleware de grupo (`group_middleware_error`)
- header de resposta invalido (`response_header_rejected`)
- falha ao gravar/ler o store de rate-limit (`ratelimit_store_write_failed`)
- query SQL recusada (`Query bloqueada por politica SQL segura`)
- erro de driver (`Erro de execucao no driver`)
- eventos Dataware: `dataware_create`, `dataware_update`, `dataware_delete`, `dataware_tenant_violation`

## Hooks
Hooks sao funcoes por estagio, executadas em ordem de registro:

```lua
local hooks = require("hooks")

hooks.register("before_request", function(req, res, context)
  return false -- true encerra o estagio
end, "auth_gate")
```

Estagios: `before_request`, `before_render`, `after_request`.

- `hooks.list(stage)` mostra os hooks registrados
- `hooks.clear(stage)` ou `hooks.clear()` limpam o registry
- erro em hook: `run_stage` retorna `hook_error` e marca a resposta como 500; dentro de `handle_request` o handler de erro reescreve o body com o codigo `hook_error`
- short-circuit sem status: 403 (ou 401 quando o hook define 401)

### Hooks padrao (security headers)
```lua
hooks.register_default_hooks({
  security_headers_path = "hooks/security_headers.lua"
})
```

- caminho padrao relativo ao diretorio de trabalho
- carregado com `dofile`; o arquivo deve retornar uma funcao
- carregado uma vez por processo
- a partir desta versao, `require("hooks.security_headers")` e usado como fallback quando o arquivo nao existe no cwd
- se nada carregar: `500` com `default_hook_load_error`

Headers injetados: `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, `Content-Security-Policy`. O estagio `after_request` roda em toda resposta (sucesso, `404`, `500`, erro de upload e short-circuits) e nao pode ser interrompido por hook de usuario.

## Diferenca entre hooks e middleware_chain
- `hooks`: API legada, ordem de registro, tres estagios, usada pelo fluxo de template
- `middleware_chain`: prioridade numerica, short-circuit em `before_request`/`before_render`, substituicao de contexto, usada pela cadeia global (`guaraci.use`)
- `middleware_chain.run_legacy` delega para `hooks.run_stage`

## Operacao
- Proteja o arquivo de log com ACL restrita.
- Faca rotacao externa (logrotate) e retencao conforme politica.
- Monitore eventos `security` e `level=error`.
- Nao registre payload completo de autenticacao; a redacao cobre chaves conhecidas, mas nao conteudo arbitrario.

## Referencias
- `src/guaraci_audit.lua`
- `src/hooks.lua`
- `hooks/security_headers.lua`
- [[Roteamento-e-Hooks]]
- [[Seguranca-e-Conformidade]]
