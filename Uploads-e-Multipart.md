# Uploads e Multipart

## Objetivo
Processar `multipart/form-data` com validacao de tipo/tamanho, armazenamento controlado e cleanup por requisicao.

## Fluxo
1. o adapter detecta `Content-Type: multipart/form-data`
2. `multipart.parse(body, content_type)` separa campos e arquivos
3. `file_manager.process_files(files, { request_id = ... })` valida e grava
4. o request recebe `form_data`, `body_table` e `files`
5. ao final do request, `file_manager.cleanup_request(context_id)` remove os arquivos gravados (cada arquivo e indexado no momento em que e gravado, entao uma falha no meio de um lote remove os anteriores)

Falha de parsing ou de validacao vira `req.upload_error`; `handle_request` responde `413 Payload too large` para `file_too_large`/`payload_too_large`, `400 Invalid upload` para erros do cliente e `500` para falha de armazenamento no servidor. O motivo cru fica em `details` apenas em dev e no log de auditoria, nunca no corpo.

## Parser (`multipart`)
- `multipart.is_multipart(content_type)`
- `multipart.parse(body, content_type)` -> `{ form_data, files, boundary }` ou `nil, erro`

Cada arquivo tem:

```lua
{
  field = "avatar",
  filename = "foto.png",
  content_type = "image/png",
  data = "<bytes>",
  size = 12345
}
```

Erros: `invalid_body`, `not_multipart`, `boundary_missing`, `boundary_not_found`.

## Validacao (`file_validator`)
Padroes:
- `max_file_size` = 25 MB
- `max_payload` = 200 MB
- MIME permitidos: `image/jpeg`, `image/png`, `application/pdf`, `text/plain`

Regras de nome:
- rejeita NUL byte, `..`, barra inicial, nome com mais de 255 caracteres
- aceita apenas letras, digitos, ponto, underscore, hifen e barra; `%` nao e permitido
- normaliza `\\` para `/`

Codigos: `invalid_filename`, `path_traversal`, `filename_too_long`, `invalid_filename_chars`, `invalid_file`, `invalid_file_size`, `file_too_large`, `mime_not_allowed`, `payload_too_large`.

## Armazenamento (`file_storage`)
Provedor local:

```lua
local file_storage = require("file_storage")
local provider = file_storage.new_local({ root_dir = os.getenv("GUARACI_UPLOAD_DIR") or "uploads" })
```

- grava em `<root_dir>/<id>_<nome_seguro>`, com `id` gerado por `guaraci_random` (`/dev/urandom` ou fallback semeado)
- o registry padrao usa `GUARACI_UPLOAD_DIR` como `root_dir` (padrao `uploads`)
- `provider:put(file)` -> `id, meta`
- `provider:get(id)`, `provider:delete(id)`, `provider:clear()`
- `file_storage.new_registry(provider)` permite trocar o provedor ativo com `set_provider`/`use`

O diretorio e criado com `mkdir -p` quando o modulo `file_manager` e carregado (o registry padrao e construido no topo do modulo), nao no primeiro upload.

## Gerenciador (`file_manager`)
```lua
local file_manager = require("file_manager")

local stored, err = file_manager.process_files(parsed.files, {
  request_id = req.context_id
})
```

- valida o conjunto antes de gravar
- devolve `{ id, field, filename, original_filename, content_type, size, path }`
- indexa os ids por `request_id`
- `cleanup(files)` remove uma lista; `cleanup_request(id)` remove o que pertence ao request
- `set_registry`/`get_registry` trocam o provedor padrao
- bloqueios sao auditados como `file_upload_blocked`

## Exemplo no template/handler

```lua
local guaraci = require("guaraci")
local file_manager = require("file_manager")

guaraci.router().post("/avatar", function(req, res)
  if req.upload_error then
    return res.json({ code = "upload_error", message = req.upload_error }, 400)
  end

  local file = req.files[1]
  if not file then
    return res.json({ code = "file_required" }, 422)
  end

  return res.json({
    id = file.id,
    filename = file.filename,
    size = file.size
  }, 201)
end)
```

## Seguranca
- O MIME vem do cliente; para defesa real, valide o conteudo (magic bytes) antes de servir o arquivo.
- Grave fora do webroot ou sirva por handler controlado.
- Nao confie no nome original: use o `id` gerado para recuperar o arquivo.
- Mantenha limites de tamanho alinhados ao proxy/servidor web.
- O cleanup apaga os arquivos ao fim do request; se precisar persistir, mova para armazenamento definitivo antes.
- O estado de uploads e por processo; em CGI o indice recomeca a cada requisicao.

## Referencias
- `src/multipart.lua`
- `src/file_validator.lua`
- `src/file_storage.lua`
- `src/file_manager.lua`
- `tests/multipart_spec.lua`
- `tests/guaraci_upload_flow_spec.lua`
