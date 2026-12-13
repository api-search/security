---
anonymous_access: false
api_key_in: []
api_specs:
- filename: microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateway Private Endpoint Connections API
  slug: microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api-openapi.yml
- filename: microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateway Private Link Resources API
  slug: microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api-openapi.yml
- filename: microsoft-azure-application-gateway-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Subscriptions API
  slug: microsoft-azure-application-gateway-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-subscriptions-api-openapi.yml
- filename: microsoft-azure-application-gateway-webapplicationfirewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Web Application Firewall Policies API
  slug: microsoft-azure-application-gateway-webapplicationfirewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-webapplicationfirewallpolicies-api-openapi.yml
- filename: microsoft-azure-application-gateway-application-gateways-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateways API
  slug: microsoft-azure-application-gateway-application-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-application-gateways-api-openapi.yml
- filename: microsoft-azure-application-gateway-operations-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Operations API
  slug: microsoft-azure-application-gateway-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-operations-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Azure Application Gateway Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Azure Application Gateway secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Azure Application Gateway
provider_slug: microsoft-azure-application-gateway
scheme_count: 1
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
    scopes: 1
  name: azure_auth
  sources:
  - openapi/microsoft-azure-application-gateway-openapi.yml
  type: oauth2
slug: microsoft-azure-application-gateway-authentication
source_filename: microsoft-azure-application-gateway-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-application-gateway-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: azure_auth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n    scopes: 1\n  description: Azure Active Directory OAuth2 Flow.\n  sources:\n  - openapi/microsoft-azure-application-gateway-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-application-gateway/authentication/microsoft-azure-application-gateway-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Layer-7
- Load Balancing
- Reverse Proxy
- WAF
- Microsoft Azure
- Web Application Firewall
---
