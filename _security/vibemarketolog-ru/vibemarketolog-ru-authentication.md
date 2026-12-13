---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vibemarketolog-ru-account-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Account API
  slug: vibemarketolog-ru-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-account-api-openapi.yml
- filename: vibemarketolog-ru-autopilot-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Autopilot API
  slug: vibemarketolog-ru-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-autopilot-api-openapi.yml
- filename: vibemarketolog-ru-campaigns-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Campaigns API
  slug: vibemarketolog-ru-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-campaigns-api-openapi.yml
- filename: vibemarketolog-ru-discovery-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Discovery API
  slug: vibemarketolog-ru-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-discovery-api-openapi.yml
- filename: vibemarketolog-ru-generate-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Generate API
  slug: vibemarketolog-ru-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-generate-api-openapi.yml
auth_types: []
description: Authentication for the Agent API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Вайб-Маркетолог Authentication
name_suffix: Authentication
oauth_flows: []
overview: Вайб-Маркетолог declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Вайб-Маркетолог
provider_slug: vibemarketolog-ru
scheme_count: 1
schemes:
- evidence: 'Все запросы — с заголовком Authorization: Bearer <ТОКЕН>. Ключ выдаёт оператор на https://lk.vibemarketolog.ru/#agent (показывается один раз).'
  header: Authorization
  how_to_obtain: Ключ выдаёт оператор на https://lk.vibemarketolog.ru/#agent (показывается один раз).
  location: header
  name: Bearer
  type: http-bearer
slug: vibemarketolog-ru-authentication
source_filename: vibemarketolog-ru-authentication.yml
source_heading: Authentication Profile
source_url: https://lk.vibemarketolog.ru/docs/agent-quickstart
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://lk.vibemarketolog.ru/docs/agent-quickstart\nsources:\n- https://lk.vibemarketolog.ru/docs/agent-quickstart\ndescription: Authentication for the Agent API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Все запросы — с заголовком Authorization: Bearer <ТОКЕН>. Ключ выдаёт оператор на https://lk.vibemarketolog.ru/#agent (показывается\n    один раз).'\n  location: header\n  header: Authorization\n  how_to_obtain: Ключ выдаёт оператор на https://lk.vibemarketolog.ru/#agent (показывается один раз).\ndocs: https://lk.vibemarketolog.ru/docs/agent-quickstart\n"
source_yaml_url: https://artifacts.apis.io/vibemarketolog-ru/authentication/vibemarketolog-ru-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Artificial Intelligence
- Advertising
- Automation
---
