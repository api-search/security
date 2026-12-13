---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ntt-communications-openapi-generated.yml
  format: yaml
  label: NTT Communications API
  slug: ntt-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntt-communications/openapi/_ae-authored/ntt-communications-openapi-generated.yml
auth_types: []
description: OAuth 2.0 client credentials flow
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NTT Communications Authentication
name_suffix: Authentication
oauth_flows: []
overview: NTT Communications declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NTT Communications
provider_slug: ntt-communications
scheme_count: 1
schemes:
- evidence: NTT Com APIでの利用は、OAuth仕様に基づきAuthorizationリクエストヘッダフィールドにaccessTokenを設定し、APIリクエストしてください。
  flows:
  - client_credentials
  how_to_obtain: clientId and clientSecret are issued from the developer portal for the target app.
  name: OAuth2
  scopes:
  - READ
  - WRITE
  token_url: https://api.ntt.com/v1/oauth/accesstokens
  type: oauth2
slug: ntt-communications-authentication
source_filename: ntt-communications-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.ntt.com/api-docs/core/oauth-api
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.ntt.com/api-docs/core/oauth-api\nsources:\n- https://developer.ntt.com/api-docs/core/oauth-api\ndescription: OAuth 2.0 client credentials flow\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: NTT Com APIでの利用は、OAuth仕様に基づきAuthorizationリクエストヘッダフィールドにaccessTokenを設定し、APIリクエストしてください。\n  flows:\n  - client_credentials\n  token_url: https://api.ntt.com/v1/oauth/accesstokens\n  scopes:\n  - READ\n  - WRITE\n  how_to_obtain: clientId and clientSecret are issued from the developer portal for the target app.\ndocs: https://developer.ntt.com/api-docs/core/oauth-api\n"
source_yaml_url: https://artifacts.apis.io/ntt-communications/authentication/ntt-communications-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telecommunications
- Cloud
- Data Center
- Security
- Enterprise
---
