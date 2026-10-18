# Banco de Dados

## Objetivo
Mitigar SQL Injection com contrato estrito no wrapper `db`.

## Arquitetura em camadas
1. Camada de modelo/query (`dataware`, `query_builder`, `auto_crud`)
2. Wrapper seguro (`db`)
3. Driver concreto (`sqlite_driver` ou driver compativel)

Beneficio tecnico:
- separa regra de negocio da execucao SQL
- centraliza politicas de seguranca em um unico ponto (`db.execute`)

## API principal
```lua
local db = require("db")
db.set_driver(driver)
local result, err = db.execute("SELECT * FROM users WHERE id = ?", { 1 })
```

## Politica de SQL seguro
Regras obrigatorias no wrapper:
- SQL com placeholder `?`
- params como array denso posicional
- quantidade de placeholders igual ao total de params
- tipos permitidos: `nil`, `boolean`, `number`, `string`
- bloqueio de multi-statement por `;`

## Driver SQLite de referencia
```lua
local sqlite_driver = require("sqlite_driver")

-- Opcao 1: modulo lsqlite3 (quando disponivel no ambiente)
local driver = assert(sqlite_driver.from_lsqlite3(":memory:"))

-- Opcao 2: conexao injetada (facil para testes/mocks)
-- local driver = assert(sqlite_driver.new(connection))

db.set_driver(driver)
```

Inicializacao via facade do framework:
```lua
local guaraci = require("guaraci")

-- Usa lsqlite3 (quando disponivel) e configura db.set_driver internamente
local ok, err = guaraci.init_dataware_sqlite({ db_path = "app.db" })
assert(ok, err)
```

Contrato do driver SQLite:
- `execute_prepared(sql, params)` obrigatorio
- `execute(sql, ...)` opcional (wrapper para compatibilidade)
- retorno esperado: array de linhas (`{ {coluna = valor}, ... }`)
- erros devem retornar `nil, "codigo_erro"` sem vazar internals

## API transacional
```lua
local db = require("db")

local ok, err = db.with_transaction(function()
	local r1, e1 = db.execute("INSERT INTO users(id,name) VALUES(?,?)", { 1, "Ana" })
	if not r1 then return nil, e1 end

	local r2, e2 = db.execute("UPDATE users SET name = ? WHERE id = ?", { "Ana Maria", 1 })
	if not r2 then return nil, e2 end

	return true
end)
```

Tambem disponivel de forma explicita:
- `db.begin()`
- `db.commit()`
- `db.rollback()`

## Exemplo completo com rollback
```lua
local ok, err = db.with_transaction(function()
	local created, create_err = db.execute(
		"INSERT INTO accounts(id, email) VALUES(?, ?)",
		{ 10, "ana@corp.com" }
	)
	if not created then
		return nil, create_err
	end

	local updated, update_err = db.execute(
		"UPDATE profiles SET account_id = ? WHERE profile_id = ?",
		{ 10, 99 }
	)
	if not updated then
		return nil, update_err
	end

	return true
end)
```

## Codigos de erro padronizados
- `db_constraint_violation` (UNIQUE/FOREIGN KEY/constraint)
- `db_busy` (contencao de acesso)
- `db_locked` (lock de tabela/banco)
- `database_error` (fallback)

Mapeamento HTTP adotado no Auto-CRUD:
- `db_constraint_violation` -> `409`
- `db_busy`/`db_locked` -> `503`
- payload padrao com `code`, `message`, `retryable`

## Comportamento
- Query fora da politica: `invalid_query`
- Falha de driver: `database_error`
- Eventos auditados em `guaraci_audit`

## Exemplo seguro
```lua
db.execute("SELECT * FROM users WHERE email = ?", { email })
```

## Exemplo bloqueado
```lua
db.execute("SELECT * FROM users WHERE email = '" .. email .. "'", {})
```

## Multi-tenancy (Fase 11)
Modelos sao criados com `require_tenant = true` e `tenant_field = "tenant_id"` por padrao.

```lua
local Order = guaraci.model("Order")
  :schema({ id = "integer|pk", total = "number|required" })
  :tenant("tenant_id")        -- habilita isolamento explicito
  -- :without_tenant()        -- desabilita para tabelas globais
```

- `:tenant(field)` liga `require_tenant` e define o campo de tenant
- `:without_tenant()` desliga a exigencia para modelos globais
- `:info()` expoe `require_tenant` e `tenant_field`

Extracao do tenant no request:

```lua
local tenancy = require("dataware_tenancy")

local tenant_id = tenancy.extract_tenant_id(req)
```

Ordem padrao: header `X-Tenant-Id`, `x-tenant-id`, `req.tenant_id`, `req.query.tenant_id`. Um extrator customizado pode ser passado como segundo argumento.

Middleware de tenant:

```lua
guaraci.use(tenancy.create_middleware(), "tenant", 15)
```

Sem tenant identificado, responde `403` com body `Tenant context required`. Com tenant, grava `tenant_id` no contexto (`context.set` quando disponivel).

Violacoes de escopo sao auditadas como `dataware_tenant_violation` via `dataware_audit`.

## Boas praticas
- Delegar toda execucao SQL ao `db` (nao chamar driver diretamente na camada de handler).
- Definir contrato de erro consistente entre persistencia e HTTP.
- Testar cenarios de falha de commit/rollback.
- Em SQLite, tratar `busy` e `locked` como erros temporarios (retry no client quando aplicavel).

## Anti-padroes
- SQL montado por concatenacao de strings de input externo.
- Operacoes mutaveis sem transacao em fluxo multi-etapa.
- Expor mensagem bruta de banco na resposta HTTP.
