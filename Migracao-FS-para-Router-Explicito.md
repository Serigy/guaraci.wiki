# Migracao FS para Router Explicito

## Objetivo
Padronizar a migracao do roteamento baseado em file-system para o router explicito do Guaraci, com foco em previsibilidade, observabilidade e seguranca.

## Contexto tecnico
O roteador de file-system continua disponivel como fallback. A partir desta versao, `handle_request` executa a cadeia global de middlewares, tenta `router_v2.match` e so entao recorre ao file-system. O router explicito traz:
- binding formal de metodo HTTP
- extracao de parametros de rota (`:id`)
- grupos de rota com prefixo e middlewares por escopo
- fluxo mais auditavel (menos comportamento implicito)

## Decisoes tecnicas
1. Compatibilidade primeiro
- O fallback de file-system foi mantido durante a janela de migracao.
- Rotas explicitas passam a ter precedencia quando casam.

2. Zero-magic no roteamento
- Rotas sao declaradas explicitamente em codigo.
- Parametros sao parte do contrato (`ctx.params`, terceiro argumento do handler) e nao inferidos por heuristica.

3. Seguranca por construcao
- Menos acoplamento a path de arquivo reduz superficie de traversal acidental.
- Middlewares globais e por grupo permitem politicas de seguranca especificas por area (`/api`, `/admin`, etc.).

## Passo a passo de migracao

### Passo 1: inventariar rotas legadas
Mapeie quais endpoints hoje dependem de resolucao por arquivo e classifique por metodo HTTP esperado.

Checklist:
- listar endpoints publicos
- identificar endpoints internos/admin
- identificar middlewares necessarios por rota

### Passo 2: declarar router explicito
Exemplo basico:

```lua
local guaraci = require("guaraci")
local router = guaraci.router()

router.get("/health", function(req, res)
  return res.json({ ok = true }, 200)
end)

router.get("/users/:id", function(req, res, ctx)
  local id = ctx.params.id
  return res.json({ id = id })
end)
```

### Passo 3: agrupar por dominio
Use grupos para separar concerns de autenticacao, auditoria e politicas de acesso.

```lua
local api = guaraci.group("/api/v1")

api.get("/orders/:id", function(req, res, ctx)
  return res.json({ order_id = ctx.params.id }, 200)
end)
```

### Passo 4: mover hooks para middlewares
Quando um hook legado aplicar regra de dominio (ex.: auth), prefira middleware explicito.

Exemplo de auth middleware:

```lua
guaraci.use(function(req, res)
  if not req.headers["Authorization"] then
    res.status = 401
    res.headers = res.headers or {}
    res.headers["Content-Type"] = "application/json; charset=utf-8"
    res.body = '{"code":"unauthorized","message":"Authorization header required","retryable":false}'
    return true
  end
end, "auth_guard", 20)
```

Middlewares de grupo (`api.use`) sao executados pelo wrapper do grupo antes do handler, em prioridade decrescente; retornar `true` faz short-circuit e pula o handler. Use a cadeia global (`guaraci.use`) para regras que valem tambem no fallback de file-system.

### Passo 5: validar nao regressao
Execute os testes automatizados e inclua casos especificos de rotas migradas.

Comandos:

```bash
lua5.4 tests/run_all.lua
```

## Antes e depois

### Antes (legado por arquivo)
- Menos declarativo para metodo HTTP.
- Acoplamento maior entre estrutura de diretorio e comportamento HTTP.

### Depois (router explicito)
- Contrato de rota visivel no codigo.
- Melhor isolamento por grupo.
- Melhor previsibilidade para revisao de seguranca.
- Precedencia explicita sobre o fallback de file-system.

## Praticas corretas
- Declarar metodos explicitamente (`get`, `post`, `put`, `delete`).
- Nomear grupos por dominio (`/api/v1`, `/admin`, `/internal`).
- Padronizar payload de erro para clientes HTTP.
- Logar rejeicoes de seguranca sem vazar detalhes sensiveis.
- Manter o fallback de file-system apenas para paginas legadas.

## Anti-padroes
- Migrar tudo em uma unica mudanca sem cobertura de teste.
- Misturar regras de auth diretamente no handler sem middleware reutilizavel.
- Presumir metodo `GET` para endpoints mutaveis.
- Depender da ordem de registro de rotas para resolver conflitos.

## Checklist de rollout
- [ ] Rotas criticas migradas para router explicito
- [ ] Middlewares de seguranca aplicados
- [ ] Casos de erro 401/403/404/409/503 validados
- [ ] Suite de testes verde
- [ ] Fallback de file-system revisado

## Relacao com roadmap
Este guia fecha a acao de Sprint 0 relacionada a migration path FS -> router explicito, agora com o router explicito efetivamente despachado pelo core.
