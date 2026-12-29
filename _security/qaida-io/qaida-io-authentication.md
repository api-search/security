---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: qaida-io-default-api-openapi.yml
  format: yaml
  label: Qaida Обратный поиск API
  slug: qaida-io-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qaida-io/openapi/qaida-io-default-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Qaida Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qaida secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qaida
provider_slug: qaida-io
scheme_count: 1
schemes:
- description: 'Персональный ключ, 48 символов: цифры и строчные латинские буквы a–f. Ровно один заголовок; в параметрах URL ключ не принимается. Выдается в кабинете на https://qaida.io после регистрации.'
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/qaida-io-openapi.yml
  type: apiKey
slug: qaida-io-authentication
source_filename: qaida-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://qaida.io/docs\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'Персональный ключ, 48 символов: цифры и строчные латинские буквы a–f. Ровно один заголовок; в параметрах\n    URL ключ не принимается. Выдается в кабинете на https://qaida.io после регистрации.'\n  sources:\n  - openapi/qaida-io-openapi.yml\ndocs: https://qaida.io/docs\nnotes:\n- 'Секретный ключ: вызывайте API со своего сервера, а не из браузера; браузерные запросы с чужих доменов блокируются\n  CORS (docs, «Ключ доступа»).'\n- Отдельный браузерный ключ, привязанный к сайту, используется только для карты и поля адреса (JS API maps.qaida.io);\n  в OpenAPI не входит.\n- POST /parse/batch требует отдельного права на аккаунте; без него 403. Право включается по запросу на qaida@tenzor-ai.com.\n- Открытое демо /demo/* работает без ключа, но только со\
  \ страниц qaida.io (иначе 403).\n- 'Remote MCP server https://mcp.qaida.io/mcp accepts the same API key as `Authorization: Bearer <key>` or `X-Api-Key:\n  <key>` (github.com/Qaida-io/qaida-api/tree/main/mcp).'\nkey_format: '48 символов: цифры и строчные латинские буквы a–f'\nprovisioning: Ключ выдается в кабинете на https://qaida.io после регистрации; дополнительные ключи — по запросу\n  на qaida@tenzor-ai.com.\n"
source_yaml_url: https://artifacts.apis.io/qaida-io/authentication/qaida-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Geocoding
- Addresses
- Address Validation
- Autocomplete
- Reverse Geocoding
- Kazakhstan
- Maps
- MCP
---
