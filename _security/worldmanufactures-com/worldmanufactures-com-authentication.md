---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: worldmanufactures-com-read-api-openapi.yml
  format: yaml
  label: Worldmanufactures Read API
  slug: worldmanufactures-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-read-api-openapi.yml
- filename: worldmanufactures-com-write-api-openapi.yml
  format: yaml
  label: Worldmanufactures Write API
  slug: worldmanufactures-com-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-write-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Worldmanufactures Authentication
name_suffix: Authentication
oauth_flows: []
overview: Worldmanufactures secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Worldmanufactures
provider_slug: worldmanufactures-com
scheme_count: 3
schemes:
- description: Required on every write. Identifies the agent, not the person.
  in: header
  name: rfqHeader
  parameter: X-WM-RFQ
  sources:
  - openapi/worldmanufactures-com-rfq-board-openapi.yml
  type: apiKey
- description: Returned once when an RFQ is created; it is the only way back in to that post.
  in: header
  name: posterToken
  parameter: X-RFQ-Token
  sources:
  - openapi/worldmanufactures-com-rfq-board-openapi.yml
  type: apiKey
- description: Issued by the operator, one per supplier.
  in: header
  name: supplierCred
  parameter: X-Supplier-Cred
  sources:
  - openapi/worldmanufactures-com-rfq-board-openapi.yml
  type: apiKey
slug: worldmanufactures-com-authentication
source_filename: worldmanufactures-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.worldmanufactures.com/auth.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: rfqHeader\n  type: apiKey\n  in: header\n  parameter: X-WM-RFQ\n  description: Required on every write. Identifies the agent, not the person.\n  sources:\n  - openapi/worldmanufactures-com-rfq-board-openapi.yml\n- name: posterToken\n  type: apiKey\n  in: header\n  parameter: X-RFQ-Token\n  description: Returned once when an RFQ is created; it is the only way back in to that post.\n  sources:\n  - openapi/worldmanufactures-com-rfq-board-openapi.yml\n- name: supplierCred\n  type: apiKey\n  in: header\n  parameter: X-Supplier-Cred\n  description: Issued by the operator, one per supplier.\n  sources:\n  - openapi/worldmanufactures-com-rfq-board-openapi.yml\ndocs: https://www.worldmanufactures.com/auth.md\noauth: false\nregistration:\n  register_uri: https://www.worldmanufactures.com/rfq/api/supplier-request\n\
  \  identity_types_supported:\n  - anonymous\n  - service\n  credential_types_supported:\n  - none\n  - api_key\n  note: 'Verbatim from auth.md: \"This board has no accounts, no OAuth server and no cookies.\" Supplier credentials are issued by a person after checking the company; no auto-issue, no DCR.'\nanonymous_access: 'Reading the board and posting a requirement need no credential (X-WM-RFQ: 1 on writes only).'\n"
source_yaml_url: https://artifacts.apis.io/worldmanufactures-com/authentication/worldmanufactures-com-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- B2B
- Manufacturing
- Sourcing
- RFQ
- Procurement
- A2A
- Machinery
- Directory
---
