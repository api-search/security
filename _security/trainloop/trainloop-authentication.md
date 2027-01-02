---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trainloop-public-api-api-openapi.yml
  format: yaml
  label: TrainLoop Public API
  slug: trainloop-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainloop/openapi/trainloop-public-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: TrainLoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrainLoop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TrainLoop
provider_slug: trainloop
scheme_count: 2
schemes:
- applies_to:
  - https://api.trainloop.ai/v1/*
  - https://api.trainloop.ai/v1/mcp
  evidence: Every /v1 operation in the OpenAPI takes an `authorization` header parameter (the document declares no securitySchemes); an anonymous call to https://api.trainloop.ai/v1/mcp answers 401 {"detail":"Bearer API key required"}.
  header: Authorization
  in: header
  name: bearer-api-key
  scheme: bearer
  type: http
- applies_to:
  - https://api.trainloop.ai/v1/mcp
  client_id: trainloop-mcp
  evidence: The MCP 401 carries WWW-Authenticate Bearer resource_metadata=https://api.trainloop.ai/v1/mcp/.well-known/oauth-protected-resource, which names authorization server https://auth.trainloop.ai/realms/trainloop (Keycloak OIDC); the provider's .mcp.json declares oauth clientId trainloop-mcp.
  issuer: https://auth.trainloop.ai/realms/trainloop
  name: trainloop-oauth
  openIdConnectUrl: https://auth.trainloop.ai/realms/trainloop/.well-known/openid-configuration
  scopes:
  - openid
  - profile
  - email
  type: openIdConnect
slug: trainloop-authentication
source_filename: trainloop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.trainloop.ai/v1/mcp\n- https://api.trainloop.ai/v1/mcp/.well-known/oauth-protected-resource\n- https://auth.trainloop.ai/realms/trainloop/.well-known/openid-configuration\n- https://api.trainloop.ai/v1/openapi.json\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - https://api.trainloop.ai/v1/*\n  - https://api.trainloop.ai/v1/mcp\n  evidence: Every /v1 operation in the OpenAPI takes an `authorization` header parameter (the document declares no securitySchemes); an anonymous call to https://api.trainloop.ai/v1/mcp answers 401 {\"detail\":\"Bearer\n    API key required\"}.\n- name: trainloop-oauth\n  type: openIdConnect\n  openIdConnectUrl: https://auth.trainloop.ai/realms/trainloop/.well-known/openid-configuration\n  issuer: https://auth.trainloop.ai/realms/trainloop\n  applies_to:\n  - https://api.trainloop.ai/v1/mcp\n  client_id: trainloop-mcp\n\
  \  scopes:\n  - openid\n  - profile\n  - email\n  evidence: The MCP 401 carries WWW-Authenticate Bearer resource_metadata=https://api.trainloop.ai/v1/mcp/.well-known/oauth-protected-resource, which names authorization server https://auth.trainloop.ai/realms/trainloop\n    (Keycloak OIDC); the provider's .mcp.json declares oauth clientId trainloop-mcp.\nsummary: Bearer API key in the Authorization header for the REST API; OAuth 2.0 / OIDC sign-in (TrainLoop login) for the remote MCP server. The developer docs (api.trainloop.ai/docs) sit behind the same\n  login, so key issuance is not publicly documented.\n"
source_yaml_url: https://artifacts.apis.io/trainloop/authentication/trainloop-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Model Training
- Evaluation
- Reinforcement Learning
- MCP
---
