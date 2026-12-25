---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lexter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lexter declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lexter
provider_slug: lexterai
scheme_count: 2
schemes:
- description: 'API key. Docs: "A chave de API poderá ser gerada via plataforma em breve, no momento peça auxilio para o nosso time de suporte."'
  header: x-api-key
  in: header
  name: apiKey
  type: apiKey
- description: The company's identifier at Lexter.ai, sent alongside x-api-key on every call.
  header: x-company-id
  in: header
  name: companyId
  type: apiKey
slug: lexterai-authentication
source_filename: lexterai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://documenter.getpostman.com/view/12667252/UVsHS7ax\ndocs: https://documenter.getpostman.com/view/12667252/UVsHS7ax\nsummary: The Lexter.ai extraction API (Postman documentation \"Lexter.ai API extrações\", published 2022-03-10) authenticates every request with two custom headers, an API key and the company identifier. No OAuth is documented.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'API key. Docs: \"A chave de API poderá ser gerada via plataforma em breve, no momento peça auxilio para o nosso time de suporte.\"'\n- name: companyId\n  type: apiKey\n  in: header\n  header: x-company-id\n  description: The company's identifier at Lexter.ai, sent alongside x-api-key on every call.\nkey_provisioning: Issued by Lexter support (self-service generation in the platform was announced as \"em breve\").\nnon_interactive: true\nevidence:\n- url: https://documenter.getpostman.com/view/12667252/UVsHS7ax\n\
  \  quote: 'A autenticação da API da Lexter.ai é realizada com uso de uma chave de API e do identificador do cliente.'\n- url: https://github.com/lexter-ai/lexter-api-examples/blob/HEAD/src/pulling.js\n  quote: '\"x-company-id\": process.env.COMPANY_ID, \"x-api-key\": process.env.API_KEY'\nnote: The documented base URL https://integrations.lexter.ai/external/v1 did not resolve in DNS on 2026-12-23, so the scheme is documented but could not be observed live.\n"
source_yaml_url: https://artifacts.apis.io/lexterai/authentication/lexterai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Legal Tech
- Artificial Intelligence
- Law Firms
- Document Automation
- Brazil
---
