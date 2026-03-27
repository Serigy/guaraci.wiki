# Banco de Dados

## Objetivo
Mitigar SQL Injection com contrato estrito no wrapper `db`.

## API principal
```lua
local db = require("db")
db.set_driver(driver)
local result, err = db.execute("SELECT * FROM users WHERE id = ?", { 1 })
```

## Regras obrigatorias
- SQL deve conter placeholder `?`
- Parametros devem ser array denso posicional
- Contagem de placeholders deve bater com parametros
- Tipos permitidos: `nil`, `boolean`, `number`, `string`
- Multi-statement com `;` e bloqueado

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
