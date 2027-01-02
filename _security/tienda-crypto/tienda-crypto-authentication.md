---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tienda-crypto-openapi-generated.yml
  format: yaml
  label: TiendaCrypto API Broker (Doug)
  slug: tienda-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tienda-crypto/openapi/_ae-authored/tienda-crypto-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TiendaCrypto Authentication
name_suffix: Authentication
oauth_flows: []
overview: TiendaCrypto declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TiendaCrypto
provider_slug: tienda-crypto
scheme_count: 2
schemes:
- description: API Key otorgada por TiendaCrypto a su compañía
  header: x-api-key
  in: header
  name: apiKey
  type: apiKey
- description: API Secret otorgada por TiendaCrypto a su compañía
  header: x-api-secret
  in: header
  name: apiSecret
  type: apiKey
slug: tienda-crypto-authentication
source_filename: tienda-crypto-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: TiendaCrypto authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developers.tiendacrypto.com/api-rest/autenticacion\ndocs: https://developers.tiendacrypto.com/api-rest/autenticacion\nsummary: Every call carries two headers, x-api-key and x-api-secret, issued by TiendaCrypto to the partner company. A failed authentication returns 403.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: API Key otorgada por TiendaCrypto a su compañía\n- name: apiSecret\n  type: apiKey\n  in: header\n  header: x-api-secret\n  description: API Secret otorgada por TiendaCrypto a su compañía\ncombined: both headers are required together on every request\nonboarding: keys issued by TiendaCrypto after company onboarding (contact via https://tiendacrypto.com/b2b); no self-serve key issuance\nwebsockets: POST https://doug-qa.tiendacrypto.com/v1/ws/auth before subscribing (per https://developers.tiendacrypto.com/api-rest/websockets)\n"
source_yaml_url: https://artifacts.apis.io/tienda-crypto/authentication/tienda-crypto-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Exchange
- Brokerage
- Fintech
- Argentina
- Payments
- Blockchain
---
