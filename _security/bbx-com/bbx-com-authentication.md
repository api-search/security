---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bbx-com-openapi-generated.yml
  format: yaml
  label: BBX API
  slug: bbx-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bbx-com/openapi/_ae-authored/bbx-com-openapi-generated.yml
auth_types: []
description: BBX Open API uses HMAC authentication where each request must include AccessKeyId, SignatureNonce, Timestamp, and Signature as query parameters.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BBX Authentication
name_suffix: Authentication
oauth_flows: []
overview: BBX declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BBX
provider_slug: bbx-com
scheme_count: 1
schemes:
- evidence: 所有 API 请求都需要包含以下认证参数：Name AccessKeyId Type string Description 您的访问密钥ID Name SignatureNonce Type string Description 签名随机数（每次请求都应不同） Name Timestamp Type string Description 请求时间戳（秒），有效期30秒 Name Signature Type string Description 使用 HmacSHA1 + Base64 生成的签名，请参考 如何获取 API 认证参数
  how_to_obtain: 要开始使用 BBX 开放 API，您需要先获取 API 凭证，请点击下方按钮咨询商务获取。
  location: query
  name: HMAC
  type: hmac
slug: bbx-com-authentication
source_filename: bbx-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.bbx.com/getting-started/llms.txt
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.bbx.com/getting-started/llms.txt\nsources:\n- https://docs.bbx.com/getting-started/llms.txt\n- https://docs.bbx.com/getting-started/accounts-and-wallets.md\n- https://docs.bbx.com/getting-started/deposits-transfers-and-withdrawals.md\n- https://api-docs.bbx.com/quickstart\ndescription: BBX Open API uses HMAC authentication where each request must include AccessKeyId, SignatureNonce, Timestamp, and Signature as query\n  parameters.\nschemes:\n- type: hmac\n  name: HMAC\n  evidence: 所有 API 请求都需要包含以下认证参数：Name AccessKeyId Type string Description 您的访问密钥ID Name SignatureNonce Type string Description 签名随机数（每次请求都应不同）\n    Name Timestamp Type string Description 请求时间戳（秒），有效期30秒 Name Signature Type string Description 使用 HmacSHA1 + Base64 生成的签名，请参考 如何获取 API 认证参数\n  location: query\n  how_to_obtain: 要开始使用 BBX 开放 API，您需要先获取 API 凭证，请点击下方按钮咨询商务获取。\ndocs: https://docs.bbx.com/getting-started/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/bbx-com/authentication/bbx-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Trading
- Stocks
- Cryptocurrency
---
