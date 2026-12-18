---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hona Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hona declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hona
provider_slug: hona
scheme_count: 1
schemes:
- description: A law firm generates a Hona API key in the Hona app (Company Settings > Integrations > Hona > Connect or View Details) and pastes it into Zapier to connect its Hona account. The header or parameter the key travels in is not published; Hona documents no direct REST API.
  header_name: null
  in: null
  name: Hona API Key
  obtained_from: 'Hona app: Company Settings > Integrations > Hona'
  quote: Generate your Hona API Key. This will be needed to establish the connection in Zapier.
  type: apiKey
slug: hona-authentication
source_filename: hona-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://support.hona.com/en/articles/9949368-how-to-integrate-your-case-management-system-with-hona-using-zapier\ndocs: https://support.hona.com/en/articles/9949368-how-to-integrate-your-case-management-system-with-hona-using-zapier\nname: Hona authentication\nschemes:\n- name: Hona API Key\n  type: apiKey\n  description: A law firm generates a Hona API key in the Hona app (Company Settings > Integrations > Hona > Connect or View Details) and pastes it into Zapier to connect its Hona account. The header or\n    parameter the key travels in is not published; Hona documents no direct REST API.\n  in: null\n  header_name: null\n  obtained_from: 'Hona app: Company Settings > Integrations > Hona'\n  quote: Generate your Hona API Key. This will be needed to establish the connection in Zapier.\nnote: Only documented use of the key is the Zapier connection; no base URL or API reference is published.\n"
source_yaml_url: https://artifacts.apis.io/hona/authentication/hona-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Legal Tech
- Personal Injury
- Law Firms
- Client Communication
- Artificial Intelligence
- Case Management
- Messaging
---
