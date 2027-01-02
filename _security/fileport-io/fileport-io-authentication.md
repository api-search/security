---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fileport-io-account-api-openapi.yml
  format: yaml
  label: Fileport Account API
  slug: fileport-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileport-io/openapi/fileport-io-account-api-openapi.yml
- filename: fileport-io-uploads-api-openapi.yml
  format: yaml
  label: Fileport Uploads API
  slug: fileport-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileport-io/openapi/fileport-io-uploads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fileport Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fileport secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fileport
provider_slug: fileport-io
scheme_count: 1
schemes:
- description: 'An API key from the API page in your Fileport account, as Authorization: Bearer fpk_…'
  key_prefix: fpk_
  name: apiKey
  scheme: bearer
  sources:
  - openapi/fileport-io-openapi.yml
  - https://fileport.io/api
  type: http
slug: fileport-io-authentication
source_filename: fileport-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fileport.io/api\ndocs: https://fileport.io/api#keys\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key from the API page in your Fileport account, as Authorization: Bearer fpk_…'\n  key_prefix: fpk_\n  sources:\n  - openapi/fileport-io-openapi.yml\n  - https://fileport.io/api\npermissions:\n- name: Full Access\n  can_use: Every call\n- name: Upload Only\n  can_use: Upload, Add Files to its own uploads and Account\n- name: Read Only\n  can_use: Get, List and Account\nnotes:\n- Keys come with every paid plan.\n- Use keys on your servers only. Browsers can't call the API, so a key in a web page never works.\n- Click the trash button on the key's row on your API page, and it stops working at once.\n"
source_yaml_url: https://artifacts.apis.io/fileport-io/authentication/fileport-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- File Transfer
- File Sharing
- Large Files
- Uploads
- Storage
- MCP
- CLI
---
