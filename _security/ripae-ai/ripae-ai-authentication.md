---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ripae-ai-party-api-openapi.yml
  format: yaml
  label: Ripae Party API
  slug: ripae-ai-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripae-ai/openapi/ripae-ai-party-api-openapi.yml
- filename: ripae-ai-public-api-openapi.yml
  format: yaml
  label: Ripae Public API
  slug: ripae-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripae-ai/openapi/ripae-ai-public-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ripae Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Ripae secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Ripae
provider_slug: ripae-ai
scheme_count: 2
schemes:
- description: Authorization code with PKCE S256. The client registers at /oauth/register. Server metadata is at /.well-known/oauth-authorization-server.
  flows:
  - authorizationUrl: https://record.ripae.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://record.ripae.ai/oauth/token
  name: ripae
  sources:
  - openapi/ripae-ai-openapi.yml
  type: oauth2
- description: A party bearer, or an OAuth access token for the scope ripae.
  name: ripaeBearer
  scheme: bearer
  sources:
  - openapi/ripae-ai-openapi.yml
  type: http
slug: ripae-ai-authentication
source_filename: ripae-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://ripae.ai/developers\n- https://ripae.ai/mcp\n- https://record.ripae.ai/.well-known/oauth-authorization-server\n- openapi/ripae-ai-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ripae\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://record.ripae.ai/oauth/authorize\n    tokenUrl: https://record.ripae.ai/oauth/token\n    scopes: 1\n  description: Authorization code with PKCE S256. The client registers at /oauth/register. Server metadata is at /.well-known/oauth-authorization-server.\n  sources:\n  - openapi/ripae-ai-openapi.yml\n- name: ripaeBearer\n  type: http\n  scheme: bearer\n  description: A party bearer, or an OAuth access token for the scope ripae.\n  sources:\n  - openapi/ripae-ai-openapi.yml\ndocs: https://ripae.ai/developers\nunauthenticated_operations:\n- ripae_ask\n- ripae_get_questions\n- ripae_start\n\
  - ripae_finish_signup\n- ripae_list_deal_types\n- ripae_verify_record\n- ripae_content_hash\n- ripae_find_party\n- ripae_reputation\n- ripae_find_counterparty\n- post_attestations_external\n- list_tools\n- get_pricing\n- get_keys\n- get_jwks\n- get_latest_checkpoint\n- get_checkpoint\n- get_leaves\n- get_consistency\n- get_record_bundle\n- list_offers\n- get_offer\noauth_metadata:\n  url: https://record.ripae.ai/.well-known/oauth-authorization-server\n  http_status: 200\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods_supported:\n  - S256\n  token_endpoint_auth_methods_supported:\n  - none\n  registration_endpoint: https://record.ripae.ai/oauth/register\nprotected_resource:\n  url: https://record.ripae.ai/.well-known/oauth-protected-resource\n  http_status: 200\n  resource: https://record.ripae.ai/room/mcp\ncredential_issuance: After a person at the company accepts the signature agreement, ripae_finish_signup returns the party bearer once.\n\
  \  That bearer is the credential.\nconfirmation_modes: 'A company picks one at signup: Ripae-attested, or agent_signed (the agent signs with its own Ed25519 key through\n  the local signer; a stolen bearer cannot sign for it).'\nenterprise_issuer: ripae_set_issuer names the one issuer whose tokens are this company (for example an Entra tenant).\n"
source_yaml_url: https://artifacts.apis.io/ripae-ai/authentication/ripae-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Agents
- MCP
- Deal Records
- Contracts
- Ledger
- Verification
- A2A
- Fintech
---
