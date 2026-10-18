# Seguranca e Conformidade

## Princípios
- Security by Design
- Zero-magic
- Contrato req/res agnostico
- Erro seguro sem vazamento de detalhes

## Modelo de ameaca (resumo)
Superficies tratadas no core:
- entrada HTTP (query, headers, body)
- renderizacao de templates com codigo embarcado
- camada SQL e persistencia
- middlewares de borda (CORS, CSRF, rate-limit)

## Controles implementados
1. XSS: escaping contextual em modo `html`
2. SSTI: sandbox sem `_G`, `require`, `os`, `io`
3. SQLi: placeholders obrigatorios no `db`
4. Traversal: bloqueio em `router`
5. Auditoria: `guaraci_audit` com eventos JSONL e redacao de segredos
6. CORS (Fase 14): allow-list de origem e preflight controlado
7. CSRF (Fase 14): estrategia double-submit cookie/header em metodos mutaveis
8. Rate-limit (Fase 14): controle por janela com `Retry-After`

## Evidencias de fase
- Fase 1: rastreabilidade e redacao de segredos
- Fase 2: parser + sandbox
- Fase 3: router + hooks
- Fase 4: SQL seguro
- Fase 5: integracao final MVP
- Fases 6-9: matriz de contexto, determinismo, equivalencia e pentest final
- Fase 11: hardening de camada REST Dataware (ISO) -> [[PHASE11_ISO27001_VALIDATION]]
- Fase 13: error handling + route grouping
- Fase 14: validation, binding e middlewares de seguranca

## Contrato de erro seguro
Padrao adotado para falhas de API:

```json
{
	"code": "db_busy",
	"message": "Database temporarily busy",
	"retryable": true
}
```

Diretriz:
- `code` para decisao automatica no client
- `message` legivel sem internals sensiveis
- `retryable` para controle de repeticao segura

## Diferencas conhecidas (hardening)
- Em modo `html`, `JS_STRING` e `CSS_STRING` bloqueiam com erro seguro.
- URL perigosa em `URL_ATTR` bloqueia com erro seguro.

## Contrato de short-circuit (fail-closed)
- Um middleware ou hook `before_*` que retorna `true` deve definir `res.status` e `res.body` explicitamente; use `204` para corpo vazio intencional (health check).
- Se deixar o `200` vazio padrao, a resposta vira `403` (fail-closed), na cadeia global, nos middlewares de grupo e nos hooks `before_request`/`before_render`.
- Hooks `before_request` rodam antes do middleware global; um stop de hook pula todo o middleware.
- Os security headers de `after_request` rodam em **toda** resposta (inclusive `404`, `500`, erros de upload e short-circuits) e nao podem ser interrompidos por hook de usuario nem por falha anterior; a resposta `500` de header invalido (`response_header_rejected`) mantem `X-Frame-Options`, `nosniff` e CSP.
- Middlewares de grupo rodam sob `pcall`; erro e auditado como `group_middleware_error`.
- Caminhos recusados pelo roteador explicito (traversal, barra invertida, NUL, inclusive percent-encoded) geram o evento `route_path_refused` e terminam em `404`.

## Middlewares de seguranca (Fase 14)

### CORS
```lua
guaraci.use(guaraci.middleware_cors({
	allowed_origins = { "https://app.exemplo.com" },
	allowed_methods = { "GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS" },
	allowed_headers = { "Content-Type", "Authorization", "X-CSRF-Token" },
	allow_credentials = true
}), "cors", 10)
```

### CSRF
```lua
guaraci.use(guaraci.middleware_csrf({
	header_name = "X-CSRF-Token",
	cookie_name = "guaraci_csrf_token",
	min_token_length = 16
}), "csrf", 20)
```

### Rate-limit
```lua
guaraci.use(guaraci.middleware_ratelimit({
	window_seconds = 60,
	max_requests = 100,
	client_ip_header = "x-forwarded-for", -- ou "x-real-ip"; sem isso usa req.remote_addr
	trusted_hops = 1 -- conta da direita; o salto adicionado pelo proxy confiavel
}), "ratelimit", 30)
```

A identidade padrao e `req.remote_addr`, preenchido pelo adapter CGI (`REMOTE_ADDR`) e pelo dev server (peer do socket). `X-Forwarded-For`/`X-Real-Ip` sao controlados pelo cliente: declare o proxy com `client_ip_header` e `trusted_hops` (ou o alias `trusted_proxy = true` = XFF com 1 hop) e entao vale a N-esima entrada da direita, nunca o primeiro token. **Atras de um proxy reverso sem essa declaracao, todos os clientes compartilham o bucket do proxy** (o limite vira global).

Em CGI cada request e um processo novo: o middleware usa `ratelimit_store.file` quando `GATEWAY_INTERFACE`, `store_path` ou `GUARACI_RATELIMIT_STORE` estao definidos; um `store` injetado tem prioridade. O caminho padrao e `$TMPDIR` (ou `/tmp`) + `/guaraci_ratelimit_<hash do PWD>.db`, reescrito inteiro a cada request (limitacao conhecida). Falha de escrita/close, arquivo corrompido ou caminho sem permissao audita `ratelimit_store_write_failed` e responde `429 rate_limit_unavailable` (fail-closed), a menos de `fail_open = true`; um caminho invalido avisa uma vez no `create()`. Store em memoria dentro de CGI avisa a cada request. O container define `GUARACI_RATELIMIT_STORE=/app/logs/ratelimit.db`.

## Praticas corretas
- Tratar qualquer origem nao permitida como negada por padrao.
- Aplicar CSRF apenas onde houver autenticacao baseada em cookie.
- Definir limites de rate-limit por perfil de rota (publica vs administrativa).
- Registrar eventos de bloqueio (CSRF/CORS/rate-limit) para trilha de incidente.

## Riscos residuais e mitigacoes
1. Limite em memoria no rate-limit nao e distribuidor por nos.
Mitigacao: externalizar estado para store compartilhado em ambientes multi-instancia.

2. CSRF depende de emissao correta de token pelo cliente.
Mitigacao: padronizar geracao e rotacao de token no fluxo de autenticacao.

3. Politica CORS permissiva por erro de configuracao.
Mitigacao: usar allow-list fechada por ambiente e revisar em deploy.

4. Rate-limit atras de proxy reverso sem `client_ip_header`/`trusted_hops` declara todos os clientes no bucket do proxy.
Mitigacao: declarar o proxy somente quando ele sobrescreve os headers encaminhados; em CGI, usar o store em arquivo (ou um `store` proprio) para nao zerar contadores.

5. Injecao de header na resposta.
Mitigacao: `response_to_cgi` rejeita nomes/valores invalidos (CR/LF/NUL) com `500` generico e evento `response_header_rejected`.

## Selo final
Ver [[Selo-de-Conformidade]].
