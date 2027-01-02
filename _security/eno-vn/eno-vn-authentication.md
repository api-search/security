---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eno-vn-ads-api-openapi.yml
  format: yaml
  label: eno.vn Ads API
  slug: eno-vn-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-ads-api-openapi.yml
- filename: eno-vn-analytics-api-openapi.yml
  format: yaml
  label: eno.vn Analytics API
  slug: eno-vn-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-analytics-api-openapi.yml
- filename: eno-vn-listings-api-openapi.yml
  format: yaml
  label: eno.vn Listings API
  slug: eno-vn-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-listings-api-openapi.yml
- filename: eno-vn-media-api-openapi.yml
  format: yaml
  label: eno.vn Media API
  slug: eno-vn-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-media-api-openapi.yml
- filename: eno-vn-oauth-api-openapi.yml
  format: yaml
  label: eno.vn OAuth API
  slug: eno-vn-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-oauth-api-openapi.yml
- filename: eno-vn-sandbox-api-openapi.yml
  format: yaml
  label: eno.vn Sandbox API
  slug: eno-vn-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-sandbox-api-openapi.yml
- filename: eno-vn-shop-api-openapi.yml
  format: yaml
  label: eno.vn Shop API
  slug: eno-vn-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-shop-api-openapi.yml
- filename: eno-vn-status-api-openapi.yml
  format: yaml
  label: eno.vn Status API
  slug: eno-vn-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-status-api-openapi.yml
- filename: eno-vn-webhooks-api-openapi.yml
  format: yaml
  label: eno.vn Webhooks API
  slug: eno-vn-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes published on the provider's pages
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: eno.vn Authentication
name_suffix: Authentication
oauth_flows: []
overview: eno.vn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: eno.vn
provider_slug: eno-vn
scheme_count: 1
schemes:
- authorize_url: https://eno.vn/oauth/authorize
  evidence: '"grant_types_supported":["client_credentials","authorization_code","refresh_token","urn:workos:agent-auth:grant-type:claim","urn:ietf:params:oauth:grant-type:jwt-bearer"]'
  flows:
  - client_credentials
  - authorization_code
  - refresh_token
  - urn:workos:agent-auth:grant-type:claim
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  name: OAuth 2.0
  scopes:
  - listings:read
  - listings:write
  - analytics:read
  - media:write
  - ads:write
  - messages:read
  - messages:write
  token_url: https://eno.vn/api/v1/oauth/token
  type: oauth2
slug: eno-vn-authentication
source_filename: eno-vn-authentication.yml
source_heading: Authentication Profile
source_url: https://eno.vn/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://eno.vn/.well-known/oauth-authorization-server\nsources:\n- https://eno.vn/.well-known/oauth-authorization-server\n- https://eno.vn/.well-known/oauth-protected-resource/api/v1\ndescription: Authentication schemes published on the provider's pages\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: '\"grant_types_supported\":[\"client_credentials\",\"authorization_code\",\"refresh_token\",\"urn:workos:agent-auth:grant-type:claim\",\"urn:ietf:params:oauth:grant-type:jwt-bearer\"]'\n  flows:\n  - client_credentials\n  - authorization_code\n  - refresh_token\n  - urn:workos:agent-auth:grant-type:claim\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  token_url: https://eno.vn/api/v1/oauth/token\n  authorize_url: https://eno.vn/oauth/authorize\n  scopes:\n  - listings:read\n  - listings:write\n  - analytics:read\n  - media:write\n  - ads:write\n  - messages:read\n  - messages:write\n\
  docs: https://eno.vn/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/eno-vn/authentication/eno-vn-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketplace
- Classifieds
- Vietnam
- Expat
---
