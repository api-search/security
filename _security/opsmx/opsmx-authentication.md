---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opsmx-openapi-generated.yml
  format: yaml
  label: OpsMx API
  slug: opsmx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmx/openapi/_ae-authored/opsmx-openapi-generated.yml
auth_types: []
description: OpsMx API authentication uses an API key passed in a request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpsMx Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpsMx declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpsMx
provider_slug: opsmx
scheme_count: 1
schemes:
- evidence: 'Authentication: API Key (To be generated from SSD UI)'
  header: X-OpsMx-ApiKey
  how_to_obtain: Generate the API key in the OpsMx UI via Setup > API Key Management and use it in the X-OpsMx-ApiKey header.
  location: header
  name: API Key
  type: apiKey
slug: opsmx-authentication
source_filename: opsmx-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.opsmx.com/administration/managing-api-key-management.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.opsmx.com/administration/managing-api-key-management.md\nsources:\n- https://docs.opsmx.com/administration/managing-api-key-management.md\n- https://docs.opsmx.com/ssd/security-risk-and-prioritization/user-guide/managing-api-key-management.md\n- https://docs.opsmx.com/isd-argo/intelligent-software-delivery-isd-for-argo/operator-manual/configure-authentication-providers-through-isd-ui.md\n- https://docs.opsmx.com/isd-argo/intelligent-software-delivery-isd-for-argo/additional-resources/create-new-account-for-argo-cd-with-api-key-and-rbac-permissions.md\ndescription: OpsMx API authentication uses an API key passed in a request header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Authentication: API Key (To be generated from SSD UI)'\n  location: header\n  header: X-OpsMx-ApiKey\n  how_to_obtain: Generate the API key in the OpsMx UI via Setup > API Key Management\
  \ and use it in the X-OpsMx-ApiKey header.\ndocs: https://docs.opsmx.com/administration/managing-api-key-management.md\n"
source_yaml_url: https://artifacts.apis.io/opsmx/authentication/opsmx-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- DevSecOps
- API Management
- Cloud
---
