# Validacao e Bind

## Objetivo
Transformar entrada externa nao confiavel em dados tipados, validados e rastreaveis antes da regra de negocio.

## Dois passos
1. `validator`: valida um payload contra um schema
2. `binder`: escolhe a fonte no request, coage tipos e entao valida

## Schema
```lua
local guaraci = require("guaraci")

local schema = guaraci.validator_schema({
  name = "string|required|min:2|max:80",
  email = "string|required|email",
  age = "integer|min:18|max:120",
  role = "string|enum:admin,editor,viewer",
  code = "string|pattern:^[A-Z][0-9]+$"
})
```

Regras (separadas por `|`):
- primeiro token: tipo (`string`, `number`, `integer`, `boolean`, `table`)
- `required`
- `min:n` / `max:n` (comprimento para strings)
- `email`
- `pattern:<padrao Lua>`
- `enum:a,b,c`

Tambem e possivel usar tabela:

```lua
local schema = guaraci.validator_schema({
  age = { type = "integer", min = 18, max = 120 },
  active = { type = "boolean" }
})
```

`email` e atalho para `string` com validacao de e-mail.

## Validacao direta
```lua
local ok, errors = guaraci.validate(payload, schema, { max_payload_bytes = 1024 * 1024 })
```

- `payload` deve ser tabela
- limite padrao de payload: 1 MB (JSON serializado)
- retorno: `true` ou `nil, errors`

Cada erro tem `{ field, code, message }`. Codigos de campo: `required`, `invalid_type`, `min_violation`, `max_violation`, `invalid_email`, `invalid_pattern`, `invalid_enum`. Codigos estruturais: `invalid_payload`, `payload_too_large`, `schema_must_be_table`, `invalid_schema_field`, `invalid_schema_rule`, `invalid_rule` (estes ultimos chegam em `_schema`).

## Bind a partir do request
```lua
local bound, errors = guaraci.bind(req, schema, { source = "body_table" })
```

- `source = "body_table"`: usa `req.body_table`
- `source = "form_data"`: usa `req.form_data`
- sem hint: usa `body_table` se nao vazio, senao `form_data`

Coercao aplicada antes da validacao:
- `string` -> `tostring`
- `number` -> `tonumber`
- `integer` -> `tonumber` com verificacao de parte inteira
- `boolean` -> aceita `true/false`, `1/0`, `yes/no`, `on/off`
- `table` -> exige tabela

Valores `nil` ou `""` sao tratados como ausentes (e `required` decide).

Falhas estruturais usam campos reservados:
- `_request`: request invalido
- `_schema`: schema invalido
- `_payload`: `body_table_required`

`validate_and_bind` e alias de `bind`.

## Exemplo HTTP
```lua
guaraci.router().post("/users", function(req, res)
  local bound, errors = guaraci.bind(req, schema)
  if not bound then
    return res.json({
      code = "validation_error",
      errors = errors
    }, 422)
  end

  return res.json({ created = true, user = bound }, 201)
end)
```

## Mapeamento recomendado

| Situacao | Status | Codigo |
|---|---|---|
| campo ausente/invalido | 422 | `validation_error` |
| payload acima do limite | 413 | `payload_too_large` |
| corpo ausente para bind | 400 | `body_table_required` |
| request invalido | 400 | `invalid_request` |

## Praticas corretas
- Declarar schema explicito para todo payload mutavel.
- Usar `req.body_table` como fonte oficial (o adapter preenche para urlencoded e multipart).
- Nao usar `validate` como substituto de autorizacao.
- Retornar erros por campo, sem ecoar o valor recebido.
- Validar cedo, antes de qualquer acesso a banco.

## Anti-padroes
- Confiar em `tonumber` sem checar `nil`.
- Validar apenas no cliente.
- Reutilizar o mesmo schema para criar e atualizar sem ajustar `required`.
- Aceitar tabela aninhada sem limite de tamanho.

## Referencias
- `src/validator.lua`
- `src/binder.lua`
- `tests/validator_spec.lua`
- `tests/binder_spec.lua`
- [[Pacote-e-API]]
