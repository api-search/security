---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tinfoil-access-api-openapi.yml
  format: yaml
  label: Tinfoil Access API
  slug: tinfoil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-access-api-openapi.yml
- filename: tinfoil-account-api-openapi.yml
  format: yaml
  label: Tinfoil Account API
  slug: tinfoil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-account-api-openapi.yml
- filename: tinfoil-api-keys-api-openapi.yml
  format: yaml
  label: Tinfoil API keys API
  slug: tinfoil-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-api-keys-api-openapi.yml
- filename: tinfoil-bunkers-api-openapi.yml
  format: yaml
  label: Tinfoil Bunkers API
  slug: tinfoil-bunkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-bunkers-api-openapi.yml
- filename: tinfoil-config-registry-api-openapi.yml
  format: yaml
  label: Tinfoil Config registry API
  slug: tinfoil-config-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-config-registry-api-openapi.yml
- filename: tinfoil-container-updates-api-openapi.yml
  format: yaml
  label: Tinfoil Container updates API
  slug: tinfoil-container-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-container-updates-api-openapi.yml
- filename: tinfoil-containers-api-openapi.yml
  format: yaml
  label: Tinfoil Containers API
  slug: tinfoil-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-containers-api-openapi.yml
- filename: tinfoil-github-models-api-openapi.yml
  format: yaml
  label: Tinfoil GitHub & models API
  slug: tinfoil-github-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-github-models-api-openapi.yml
- filename: tinfoil-projects-api-openapi.yml
  format: yaml
  label: Tinfoil Projects API
  slug: tinfoil-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-projects-api-openapi.yml
- filename: tinfoil-secrets-api-openapi.yml
  format: yaml
  label: Tinfoil Secrets API
  slug: tinfoil-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-secrets-api-openapi.yml
- filename: tinfoil-volumes-api-openapi.yml
  format: yaml
  label: Tinfoil Volumes API
  slug: tinfoil-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-volumes-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Tinfoil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tinfoil secures its APIs with http and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tinfoil
provider_slug: tinfoil
scheme_count: 4
schemes:
- applies_to: Controlplane API (https://api.tinfoil.sh)
  description: An admin API key. Personal admin keys reach the API key, billing and Account endpoints for the creator's personal account; the other endpoints need an organization admin key. Security requirement entries list the permission a scoped key needs for the operation.
  header: 'Authorization: Bearer YOUR_ADMIN_KEY'
  issued_from: Tinfoil dashboard (requires a signed-in user session, not another admin key)
  key_prefix: admin_
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tinfoil-controlplane-api-openapi.yml
  - https://docs.tinfoil.sh/admin/admin-api.md
  type: http
- applies_to: Controlplane API Bunker and account endpoints
  description: A registered app's OAuth token with scope bunkers:manage. It can read the selected account and manage only Bunkers the app created for that user in that account.
  name: bunkerOAuth
  scheme: bearer
  sources:
  - openapi/tinfoil-controlplane-api-openapi.yml
  - https://docs.tinfoil.sh/guides/connect-tinfoil-account.md
  token_prefix: bkr_
  type: http
- applies_to: Inference API (https://inference.tinfoil.sh/v1)
  description: 'Inference API key created in the dashboard under Inference API, optionally with an expiration, token limits or a spend limit; sent as ''Authorization: Bearer <YOUR_API_KEY>''. Also accepted by the confidential web-search MCP server.'
  key_prefix: tk_
  name: inferenceApiKey
  scheme: bearer
  sources:
  - https://docs.tinfoil.sh/get-api-key.md
  - https://docs.tinfoil.sh/sdk/direct-api-access.md
  type: http
- description: OAuth 2.0 authorization code flow with PKCE that lets a third-party app obtain an inference API key (tk_...) or a Bunker access token (bkr_...) for the user's personal or organization account. Registration is optional for inference and required for Bunkers; dashboard clients are public and use PKCE without a client secret.
  flows:
    authorizationCode:
      authorizationUrl: https://dash.tinfoil.sh/oauth/authorize
      pkce: required
      scopes:
        bunkers:manage: Bunker access (omit scope for inference)
      tokenUrl: https://api.tinfoil.sh/oauth/token
  name: connectTinfoilAccount
  sources:
  - https://docs.tinfoil.sh/guides/connect-tinfoil-account.md
  type: oauth2
slug: tinfoil-authentication
source_filename: tinfoil-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.tinfoil.sh/admin/admin-api.md\ndocs: https://docs.tinfoil.sh/admin/admin-api#authentication\nsummary:\n  types:\n  - http\n  - oauth2\n  note: Inference (inference.tinfoil.sh, OpenAI-compatible) uses an inference API key as a bearer token; the Controlplane/Admin API (api.tinfoil.sh) uses an admin\n    API key prefixed admin_ as a bearer token, or a registered app's Bunker OAuth token. The SDKs additionally verify the enclave attestation before sending any request.\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  applies_to: Controlplane API (https://api.tinfoil.sh)\n  key_prefix: admin_\n  description: An admin API key. Personal admin keys reach the API key, billing and Account endpoints for the creator's personal account; the other endpoints need\n    an organization admin key. Security requirement entries list the permission a scoped key needs for the operation.\n  header: 'Authorization: Bearer YOUR_ADMIN_KEY'\n\
  \  issued_from: Tinfoil dashboard (requires a signed-in user session, not another admin key)\n  sources:\n  - openapi/tinfoil-controlplane-api-openapi.yml\n  - https://docs.tinfoil.sh/admin/admin-api.md\n- name: bunkerOAuth\n  type: http\n  scheme: bearer\n  applies_to: Controlplane API Bunker and account endpoints\n  token_prefix: bkr_\n  description: A registered app's OAuth token with scope bunkers:manage. It can read the selected account and manage only Bunkers the app created for that user in\n    that account.\n  sources:\n  - openapi/tinfoil-controlplane-api-openapi.yml\n  - https://docs.tinfoil.sh/guides/connect-tinfoil-account.md\n- name: inferenceApiKey\n  type: http\n  scheme: bearer\n  applies_to: Inference API (https://inference.tinfoil.sh/v1)\n  key_prefix: tk_\n  description: 'Inference API key created in the dashboard under Inference API, optionally with an expiration, token limits or a spend limit; sent as ''Authorization:\n    Bearer <YOUR_API_KEY>''. Also accepted by\
  \ the confidential web-search MCP server.'\n  sources:\n  - https://docs.tinfoil.sh/get-api-key.md\n  - https://docs.tinfoil.sh/sdk/direct-api-access.md\n- name: connectTinfoilAccount\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://dash.tinfoil.sh/oauth/authorize\n      tokenUrl: https://api.tinfoil.sh/oauth/token\n      pkce: required\n      scopes:\n        bunkers:manage: Bunker access (omit scope for inference)\n  description: OAuth 2.0 authorization code flow with PKCE that lets a third-party app obtain an inference API key (tk_...) or a Bunker access token (bkr_...) for\n    the user's personal or organization account. Registration is optional for inference and required for Bunkers; dashboard clients are public and use PKCE without\n    a client secret.\n  sources:\n  - https://docs.tinfoil.sh/guides/connect-tinfoil-account.md\ndocs_more:\n- https://docs.tinfoil.sh/get-api-key\n- https://docs.tinfoil.sh/guides/connect-tinfoil-account\n- https://docs.tinfoil.sh/sdk/direct-api-access\n"
source_yaml_url: https://artifacts.apis.io/tinfoil/authentication/tinfoil-authentication.yml
summary_line: http/oauth2 · 4 schemes
tags:
- Company
- Artificial Intelligence
- Confidential Computing
- Privacy
- Inference
- Secure Enclaves
- Attestation
- LLM
- Containers
- AI Agents
---
