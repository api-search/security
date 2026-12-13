---
anonymous_access: false
api_key_in: []
api_specs:
- filename: renkeimap-jp-openapi-generated.yml
  format: yaml
  label: IT連携マップ API
  slug: renkeimap-jp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renkeimap-jp/openapi/_ae-authored/renkeimap-jp-openapi-generated.yml
auth_types: []
description: Authentication methods published on IT連携マップ pages.
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: IT連携マップ Authentication
name_suffix: Authentication
oauth_flows: []
overview: IT連携マップ declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: IT連携マップ
provider_slug: renkeimap-jp
scheme_count: 5
schemes:
- evidence: 'board ○ APIキー APIトークン APIキーとAPIトークンの二つをヘッダーに指定 2方式の併用が必須: ①APIキー（x-api-key ヘッダー・アカウントで1つ発行）'
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
- authorize_url: /oauth/authorize
  evidence: freee会計 ◎ OAuth スコープ 認可はOAuth、権限は読み取りと書き込み OAuth2（authorization_code）。
  flows:
  - authorization_code
  name: freee_accounting
  type: oauth2
- authorize_url: /oauth/authorize
  evidence: マネーフォワード クラウド経費 ◎ OAuth アクセストークン OAuth認可で、承認した本人の権限のトークンが出る OAuth 2.0（Authorization Code Grant）。securityDefinitions は `mf_expense_oauth`（authorizationUrl /oauth/authorize、tokenUrl /oauth/token）。
  flows:
  - authorization_code
  name: moneyforward_expense
  scopes:
  - office_setting:write
  - user_setting:write
  - transaction:write
  - report:write
  - account:write
  - public_resource:read
  type: oauth2
- evidence: invox ◎ OAuth2.0 アクセストークン クライアントID OAuth2.0で、クライアントIDはinvoxが発行する
  flows:
  - client_credentials
  name: invox
  type: oauth2
- evidence: Misoca ◎ OAuth2 read write OAuth2.0。トークンは 1 日で切れる
  flows:
  - authorization_code
  name: misoca
  scopes:
  - read
  - write
  type: oauth2
slug: renkeimap-jp-authentication
source_filename: renkeimap-jp-authentication.yml
source_heading: Authentication Profile
source_url: https://renkeimap.jp/guide/learn/api-key
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://renkeimap.jp/guide/learn/api-key\nsources:\n- https://renkeimap.jp/guide/learn/api-key\n- https://renkeimap.jp/guide/learn/api-key-leak\n- https://renkeimap.jp/guide/learn/oauth\n- https://renkeimap.jp/guide/fix/agent-token-cost\ndescription: Authentication methods published on IT連携マップ pages.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'board ○ APIキー APIトークン APIキーとAPIトークンの二つをヘッダーに指定 2方式の併用が必須: ①APIキー（x-api-key ヘッダー・アカウントで1つ発行）'\n  location: header\n  header: x-api-key\n- type: oauth2\n  name: freee_accounting\n  evidence: freee会計 ◎ OAuth スコープ 認可はOAuth、権限は読み取りと書き込み OAuth2（authorization_code）。\n  flows:\n  - authorization_code\n  authorize_url: /oauth/authorize\n- type: oauth2\n  name: moneyforward_expense\n  evidence: マネーフォワード クラウド経費 ◎ OAuth アクセストークン OAuth認可で、承認した本人の権限のトークンが出る OAuth 2.0（Authorization Code Grant）。securityDefinitions は `mf_expense_oauth`（authorizationUrl\n\
  \    /oauth/authorize、tokenUrl /oauth/token）。\n  flows:\n  - authorization_code\n  authorize_url: /oauth/authorize\n  scopes:\n  - office_setting:write\n  - user_setting:write\n  - transaction:write\n  - report:write\n  - account:write\n  - public_resource:read\n- type: oauth2\n  name: invox\n  evidence: invox ◎ OAuth2.0 アクセストークン クライアントID OAuth2.0で、クライアントIDはinvoxが発行する\n  flows:\n  - client_credentials\n- type: oauth2\n  name: misoca\n  evidence: Misoca ◎ OAuth2 read write OAuth2.0。トークンは 1 日で切れる\n  flows:\n  - authorization_code\n  scopes:\n  - read\n  - write\ndocs: https://renkeimap.jp/guide/learn/api-key\n"
source_yaml_url: https://artifacts.apis.io/renkeimap-jp/authentication/renkeimap-jp-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Integration
- Software-as-a-Service
- Japanese
---
