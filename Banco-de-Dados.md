# Banco de Dados

## Objetivo
Mitigar SQL Injection com contrato estrito no wrapper `db`.

## API principal
```lua
local db = require("db")
db.set_driver(driver)
local result, err = db.execute("SELECT * FROM users WHERE id = ?", { 1 })
```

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
local nika = require("nika")

-- Usa lsqlite3 (quando disponivel) e configura db.set_driver internamente
local ok, err = nika.init_dataware_sqlite({ db_path = "app.db" })
assert(ok, err)
```

Contrato do driver SQLite:
- `execute_prepared(sql, params)` obrigatorio
- `execute(sql, ...)` opcional (wrapper para compatibilidade)
- retorno esperado: array de linhas (`{ {coluna = valor}, ... }`)
- erros devem retornar `nil, "codigo_erro"` sem vazar internals

## Regras obrigatorias
- SQL deve conter placeholder `?`
- Parametros devem ser array denso posicional
- Contagem de placeholders deve bater com parametros
- Tipos permitidos: `nil`, `boolean`, `number`, `string`
- Multi-statement com `;` e bloqueado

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

## Codigos de erro padronizados
- `db_constraint_violation` (UNIQUE/FOREIGN KEY/constraint)
- `db_busy` (contencao de acesso)
- `db_locked` (lock de tabela/banco)
- `database_error` (fallback)

## Comportamento
- Query fora da politica: `invalid_query`
- Falha de driver: `database_error`
- Eventos auditados em `nika_audit`

## Exemplo seguro
```lua
db.execute("SELECT * FROM users WHERE email = ?", { email })
```

## Exemplo bloqueado
```lua
db.execute("SELECT * FROM users WHERE email = '" .. email .. "'", {})
```
