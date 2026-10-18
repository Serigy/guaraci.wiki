# Migracao FS para Router Explicito

## Objetivo
Padronizar a migracao do roteamento baseado em file-system para o router explicito do Guaraci, com foco em previsibilidade, observabilidade e seguranca.

## Contexto tecnico
A camada antiga baseada em resolucao por arquivo foi mantida em modo deprecado para reduzir risco de ruptura, enquanto o router explicito introduz:
- binding formal de metodo HTTP
- extracao de parametros de rota (`:id`)
- grupos de rota com middlewares por escopo
- fluxo mais auditavel (menos comportamento implicito)

## Decisoes tecnicas
1. Compatibilidade primeiro
- O comportamento legado foi mantido durante a janela de migracao.
- Warnings de deprecacao permitem adocao progressiva por modulo.

2. Zero-magic no roteamento
- Rotas sao declaradas explicitamente em codigo.
- Parametros sao parte do contrato (`req.params`) e nao inferidos por heuristica.

3. Seguranca por construcao
- Menos acoplamento a path de arquivo reduz superficie de traversal acidental.
- Middlewares por grupo permitem politicas de seguranca especificas por area (`/api`, `/admin`, etc.).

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

router.get("/users/:id", function(req, res)
  local id = req.params.id
  return res.json({ id = id })
end)
```

### Passo 3: agrupar por dominio
Use grupos para separar concerns de autenticacao, auditoria e politicas de acesso.

```lua
local api = guaraci.group("/api/v1")

api.get("/orders/:id", function(req, res)
  return res.json({ order_id = req.params.id }, 200)
end)
```

### Passo 4: mover hooks para middlewares
Quando um hook legado aplicar regra de dominio (ex.: auth), prefira middleware explicito por escopo.

Exemplo de auth middleware:

```lua
guaraci.use(function(req, res)
  if not req.headers["Authorization"] then
    return res.json({
      code = "unauthorized",
      message = "Authorization header required",
      retryable = false
    }, 401), true
  end
end, "auth_guard", 20)
```

### Passo 5: validar nao regressao
Execute os testes automatizados e inclua casos especificos de rotas migradas.

Comandos:

```bash
lua tests/run_all.lua
```

## Antes e depois

### Antes (legado por arquivo)
- Menos declarativo para metodo HTTP.
- Acoplamento maior entre estrutura de diretorio e comportamento HTTP.

### Depois (router explicito)
- Contrato de rota visivel no codigo.
- Melhor isolamento por grupo.
- Melhor previsibilidade para revisao de seguranca.

## Praticas corretas
- Declarar metodos explicitamente (`get`, `post`, `put`, `delete`).
- Nomear grupos por dominio (`/api/v1`, `/admin`, `/internal`).
- Padronizar payload de erro para clientes HTTP.
- Logar rejeicoes de seguranca sem vazar detalhes sensiveis.

## Anti-padroes
- Migrar tudo em uma unica mudanca sem cobertura de teste.
- Misturar regras de auth diretamente no handler sem middleware reutilizavel.
- Presumir metodo `GET` para endpoints mutaveis.

## Checklist de rollout
- [ ] Rotas criticas migradas para router explicito
- [ ] Middlewares de seguranca aplicados por grupo
- [ ] Casos de erro 401/403/404/409/503 validados
- [ ] Suite de testes verde
- [ ] Warnings de deprecacao monitorados

## Relacao com roadmap
Este guia fecha a acao de Sprint 0 relacionada a migration path FS -> router explicito, preparando a base para releases com descontinuacao controlada do modo legado.
