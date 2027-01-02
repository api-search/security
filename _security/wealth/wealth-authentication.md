---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Wealth.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wealth.com declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Wealth.com
provider_slug: wealth
scheme_count: 5
schemes:
- api: Wealth.com Advisor API
  description: 'Basic authentication with a Wealth.com Advisor API username and password ("Authorization: Basic xxxxxxxxxxxxx"). Accepted by Advisor API v1 operations.'
  id: basic
  scheme: basic
  type: http
- api: Wealth.com Advisor API
  description: OAuth2 Authorization Code flow for advisor user sign-in; PKCE (S256) recommended and may be required for public clients. Bearer access token is an RS256-signed JWT with a kid header, verifiable against the authorization server JWKS. ID tokens are not accepted. Access tokens approximately 1 hour; refresh tokens typically up to 30 days (subject to environment configuration).
  flows:
  - authorizationCode
  - refreshToken
  id: oauth2-user
  note: Docs say other operations (deleting clients, asset management, top accounts, document operations) are not available with OAuth2 user tokens.
  operations:
  - createClient
  - updateClient
  - getClient
  - listClients
  - getPrimaryDocumentRecommendation
  - getQuizQuestions
  type: oauth2
- api: Wealth.com Advisor API
  description: Machine-to-machine client credentials. The backend exchanges client_id and client_secret at POST https://advisor-api.wealth.com/v2/auth/token for a short-lived bearer token (response fields access_token, token_type Bearer, expiration_date).
  id: m2m-bearer
  operations_text: Advisor API v2 top-account APIs and v1 GET /v1/clients, GET /v1/clients/{user_wid}, GET /v1/clients/by-external-id/{external_id}, and create, list, get, update, delete documents beneath either client path. Other v1 operations do not accept M2M tokens.
  scheme: bearer
  token_url: https://advisor-api.wealth.com/v2/auth/token
  type: http
- api: Wealth MCP
  description: Remote MCP server at https://mcp.wealth.com/mcp uses OAuth 2.0 against identity.wealth.com with the advisor's existing Wealth.com credentials; no API key. Client-credentials tokens are refused on every client-data tool.
  id: mcp-oauth2
  type: oauth2
- api: Ester Embed SDK
  description: Session tokens for the Ester embed are minted by the integrator backend against sentinel-api.wealth.com using mutual TLS with a per-environment client certificate obtained via enroll.wealth.com.
  id: ester-mtls
  type: mutualTLS
slug: wealth-authentication
source_filename: wealth-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wealth.com authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://developer.wealth.com/advisor/authentication\n- https://developer.wealth.com/advisor/m2m-authentication\n- https://developer.wealth.com/mcp/security\n- https://developer.wealth.com/ester/embed-sdk\ndocs: https://developer.wealth.com/advisor/authentication\nschemes:\n- id: basic\n  type: http\n  scheme: basic\n  api: Wealth.com Advisor API\n  description: 'Basic authentication with a Wealth.com Advisor API username and password (\"Authorization: Basic xxxxxxxxxxxxx\"). Accepted by Advisor API v1 operations.'\n- id: oauth2-user\n  type: oauth2\n  flows: [authorizationCode, refreshToken]\n  api: Wealth.com Advisor API\n  description: OAuth2 Authorization Code flow for advisor user sign-in; PKCE (S256) recommended and may be required for public clients. Bearer access token is an RS256-signed JWT with a kid header, verifiable against the authorization server JWKS. ID tokens are not accepted.\
  \ Access tokens approximately 1 hour; refresh tokens typically up to 30 days (subject to environment configuration).\n  operations: [createClient, updateClient, getClient, listClients, getPrimaryDocumentRecommendation, getQuizQuestions]\n  note: Docs say other operations (deleting clients, asset management, top accounts, document operations) are not available with OAuth2 user tokens.\n- id: m2m-bearer\n  type: http\n  scheme: bearer\n  api: Wealth.com Advisor API\n  description: Machine-to-machine client credentials. The backend exchanges client_id and client_secret at POST https://advisor-api.wealth.com/v2/auth/token for a short-lived bearer token (response fields access_token, token_type Bearer, expiration_date).\n  token_url: https://advisor-api.wealth.com/v2/auth/token\n  operations_text: 'Advisor API v2 top-account APIs and v1 GET /v1/clients, GET /v1/clients/{user_wid}, GET /v1/clients/by-external-id/{external_id}, and create, list, get, update, delete documents beneath either client\
  \ path. Other v1 operations do not accept M2M tokens.'\n- id: mcp-oauth2\n  type: oauth2\n  api: Wealth MCP\n  description: Remote MCP server at https://mcp.wealth.com/mcp uses OAuth 2.0 against identity.wealth.com with the advisor's existing Wealth.com credentials; no API key. Client-credentials tokens are refused on every client-data tool.\n- id: ester-mtls\n  type: mutualTLS\n  api: Ester Embed SDK\n  description: Session tokens for the Ester embed are minted by the integrator backend against sentinel-api.wealth.com using mutual TLS with a per-environment client certificate obtained via enroll.wealth.com.\nwebhooks:\n  description: Every webhook payload is accompanied by a wealth-api-key header that must match the ApiKey (UUID, max 64) Wealth.com provides per customer; Wealth.com rotates the key.\n  source: https://developer.wealth.com/advisor/webhooks\n"
source_yaml_url: https://artifacts.apis.io/wealth/authentication/wealth-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Estate Planning
- Tax Planning
- Wealth Management
- Financial Advisors
- Fintech
- Artificial Intelligence
---
