---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rusender-ru-default-api-openapi.yml
  format: yaml
  label: RuSender Аккаунт API
  slug: rusender-ru-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rusender-ru/openapi/rusender-ru-default-api-openapi.yml
auth_types: []
description: Authentication for RuSender API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RuSender Authentication
name_suffix: Authentication
oauth_flows: []
overview: RuSender declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RuSender
provider_slug: rusender-ru
scheme_count: 1
schemes:
- evidence: Все запросы публичного API требуют Bearer-токен в заголовке Authorization.
  header: Authorization
  how_to_obtain: Личный кабинет → Интеграции → API → Создать API-ключ. Скопируйте токен из открывшегося окна.
  location: header
  name: Bearer
  type: http-bearer
slug: rusender-ru-authentication
source_filename: rusender-ru-authentication.yml
source_heading: Authentication Profile
source_url: https://rusender.ru/docs/auth/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rusender.ru/docs/auth/\nsources:\n- https://rusender.ru/docs/auth/\n- https://rusender.ru/docs/getting-started/\ndescription: Authentication for RuSender API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Все запросы публичного API требуют Bearer-токен в заголовке Authorization.\n  location: header\n  header: Authorization\n  how_to_obtain: Личный кабинет → Интеграции → API → Создать API-ключ. Скопируйте токен из открывшегося окна.\nnote: No OAuth2 flows or other authentication schemes are described on the referenced pages.\ndocs: https://rusender.ru/docs/auth/\n"
source_yaml_url: https://artifacts.apis.io/rusender-ru/authentication/rusender-ru-authentication.yml
summary_line: 1 scheme
tags:
- Email Marketing
- Russian
- Software-as-a-Service
- Marketing Automation
---
