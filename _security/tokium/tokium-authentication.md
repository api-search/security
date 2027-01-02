---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TOKIUM Authentication
name_suffix: Authentication
oauth_flows: []
overview: TOKIUM declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TOKIUM
provider_slug: tokium
scheme_count: 1
schemes:
- evidence:
  - 画面上部に発行したAPIキー（ktk_ から始まる文字列）が表示されます。
  - APIキーは、発行したユーザーご本人の権限の範囲でのみ動作します。
  - APIキーは1ユーザーあたり10個まで発行できます。
  - 発行したキーに有効期限はありません。
  - 現在は発行できません。発行したAPIキーは、発行したユーザーの権限の範囲で、閲覧と編集の両方が行えます。
  expiry: none ("発行したキーに有効期限はありません。")
  issuance: Self-service from ユーザー設定 > API キー tab in TOKIUM契約管理; the full key is shown only once, immediately after issuance.
  key_prefix: ktk_
  max_keys_per_user: 10
  name: TOKIUM契約管理 API key
  revocation: Self-service by the issuing user only (administrators cannot revoke other users' keys); revocation is irreversible.
  scope_model: The key acts only within the issuing user's own permissions and organization; read-only keys cannot currently be issued.
  transport: not published
  type: apiKey
slug: tokium-authentication
source_filename: tokium-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://support.keihi.com/tokium-contract/api-key\ndocs: https://support.keihi.com/tokium-contract/api-key\nname: TOKIUM authentication\napi: tokium:tokium-contract-management-api\nschemes:\n- type: apiKey\n  name: TOKIUM契約管理 API key\n  key_prefix: ktk_\n  issuance: Self-service from ユーザー設定 > API キー tab in TOKIUM契約管理; the full key is shown only once, immediately after issuance.\n  scope_model: The key acts only within the issuing user's own permissions and organization; read-only keys cannot currently be issued.\n  expiry: none (\"発行したキーに有効期限はありません。\")\n  max_keys_per_user: 10\n  revocation: Self-service by the issuing user only (administrators cannot revoke other users' keys); revocation is irreversible.\n  transport: not published\n  evidence:\n  - 画面上部に発行したAPIキー（ktk_ から始まる文字列）が表示されます。\n  - APIキーは、発行したユーザーご本人の権限の範囲でのみ動作します。\n  - APIキーは1ユーザーあたり10個まで発行できます。\n  - 発行したキーに有効期限はありません。\n  - 現在は発行できません。発行したAPIキーは、発行したユーザーの権限の範囲で、閲覧と編集の両方が行えます。\n\
  note: The help page states the API specification and MCP integration method are not currently published (※APIの仕様、およびAIツールとの連携（MCP連携）の方法は、現在公開しておりません。), so the header/parameter name used to send the key is not documented. No OAuth is documented.\n"
source_yaml_url: https://artifacts.apis.io/tokium/authentication/tokium-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Accounting
- Expense Management
- Invoicing
- Fintech
- Software-as-a-Service
- Artificial Intelligence
- Japan
---
