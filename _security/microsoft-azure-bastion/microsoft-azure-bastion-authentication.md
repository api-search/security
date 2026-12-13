---
anonymous_access: false
api_key_in: []
api_specs:
- filename: microsoft-azure-bastion-bastionhosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastionhosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionhosts-api-openapi.yml
- filename: microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Shareable Link API
  slug: microsoft-azure-bastion-bastionshareablelink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
- filename: microsoft-azure-bastion-bastion-hosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastion-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastion-hosts-api-openapi.yml
- filename: microsoft-azure-bastion-operations-api-openapi.yml
  format: yaml
  label: Azure Bastion Operations API
  slug: microsoft-azure-bastion-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-operations-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Azure Bastion Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Azure Bastion secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Azure Bastion
provider_slug: microsoft-azure-bastion
scheme_count: 1
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
    scopes: 1
  name: azure_auth
  sources:
  - openapi/microsoft-azure-bastion-openapi.yml
  type: oauth2
slug: microsoft-azure-bastion-authentication
source_filename: microsoft-azure-bastion-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-bastion-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: azure_auth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n    scopes: 1\n  description: Azure Active Directory OAuth2 Flow.\n  sources:\n  - openapi/microsoft-azure-bastion-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-bastion/authentication/microsoft-azure-bastion-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Bastion
- RDP
- Remote Access
- Secure Access
- SSH
---
