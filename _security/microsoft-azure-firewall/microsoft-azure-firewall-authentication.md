---
anonymous_access: false
api_key_in: []
api_specs:
- filename: microsoft-azure-firewall-firewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policies API
  slug: microsoft-azure-firewall-firewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicies-api-openapi.yml
- filename: microsoft-azure-firewall-firewallpolicykubeselectorgroups-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policy Kube Selector Groups API
  slug: microsoft-azure-firewall-firewallpolicykubeselectorgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicykubeselectorgroups-api-openapi.yml
- filename: microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policy Rule Collection Groups API
  slug: microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api-openapi.yml
- filename: microsoft-azure-firewall-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Firewall Subscriptions API
  slug: microsoft-azure-firewall-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-subscriptions-api-openapi.yml
- filename: microsoft-azure-firewall-firewalls-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewalls API
  slug: microsoft-azure-firewall-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewalls-api-openapi.yml
- filename: microsoft-azure-firewall-operations-api-openapi.yml
  format: yaml
  label: Azure Firewall Operations API
  slug: microsoft-azure-firewall-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-operations-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Azure Firewall Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Azure Firewall secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Azure Firewall
provider_slug: microsoft-azure-firewall
scheme_count: 1
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
    scopes: 1
  name: azure_auth
  sources:
  - openapi/microsoft-azure-firewall-openapi.yml
  type: oauth2
slug: microsoft-azure-firewall-authentication
source_filename: microsoft-azure-firewall-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-firewall-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: azure_auth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n    scopes: 1\n  description: Azure Active Directory OAuth2 Flow.\n  sources:\n  - openapi/microsoft-azure-firewall-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-firewall/authentication/microsoft-azure-firewall-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Cloud Security
- Firewall
- Network Security
- Threat Protection
---
