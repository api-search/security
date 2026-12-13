---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proxymail-qa-addresses-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Addresses API
  slug: proxymail-qa-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-addresses-api-openapi.yml
- filename: proxymail-qa-cleanup-list-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Cleanup List API
  slug: proxymail-qa-cleanup-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-cleanup-list-api-openapi.yml
- filename: proxymail-qa-flow-checks-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Flow Checks API
  slug: proxymail-qa-flow-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-flow-checks-api-openapi.yml
- filename: proxymail-qa-form-sections-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Form Sections API
  slug: proxymail-qa-form-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-form-sections-api-openapi.yml
- filename: proxymail-qa-form-values-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Form Values API
  slug: proxymail-qa-form-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-form-values-api-openapi.yml
- filename: proxymail-qa-project-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Project API
  slug: proxymail-qa-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-project-api-openapi.yml
- filename: proxymail-qa-runs-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Runs API
  slug: proxymail-qa-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-runs-api-openapi.yml
- filename: proxymail-qa-signup-starters-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Signup Starters API
  slug: proxymail-qa-signup-starters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-signup-starters-api-openapi.yml
- filename: proxymail-qa-variants-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Variants API
  slug: proxymail-qa-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-variants-api-openapi.yml
auth_types: []
description: Authentication methods for Proxy Mail QA as documented.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Proxy Mail QA Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proxy Mail QA declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Proxy Mail QA
provider_slug: proxymail-qa
scheme_count: 3
schemes:
- evidence: keep it in an environment variable such as PROXYMAIL_QA_API_KEY , never in code you share.
  name: API key
  type: apiKey
- evidence: grant_type=urn:workos:agent-auth:grant-type:claim&claim_token=qa_oac…
  how_to_obtain: Register via POST https://api.proxymail.qa/agent/identity with {"type":"service_auth","login_hint":"person@example.com","client_name":"…"} to receive a claim_token, then poll the token endpoint until the person enters the user_code.
  name: Method 1 service_auth (device‑like flow)
  scopes:
  - mcp
  token_url: https://api.proxymail.qa/oauth/token
  type: oauth2
- evidence: 'Grant: authorization code with PKCE (S256), scope mcp, resource https://api.proxymail.qa/mcp.'
  how_to_obtain: Dynamic client registration at https://api.proxymail.qa/oauth/register, then perform the authorization code flow with PKCE; the person signs in via browser and authorizes the app.
  name: Method 2 browser OAuth (authorization code with PKCE)
  scopes:
  - mcp
  token_url: https://api.proxymail.qa/oauth/token
  type: oauth2
slug: proxymail-qa-authentication
source_filename: proxymail-qa-authentication.yml
source_heading: Authentication Profile
source_url: https://proxymail.qa/docs/api-keys
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://proxymail.qa/docs/api-keys\nsources:\n- https://proxymail.qa/docs/api-keys\n- https://proxymail.qa/auth/firebase\n- https://proxymail.qa/docs/api-keys\n- https://proxymail.qa/auth.md\ndescription: Authentication methods for Proxy Mail QA as documented.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: keep it in an environment variable such as PROXYMAIL_QA_API_KEY , never in code you share.\n- type: oauth2\n  name: Method 1 service_auth (device‑like flow)\n  evidence: grant_type=urn:workos:agent-auth:grant-type:claim&claim_token=qa_oac…\n  token_url: https://api.proxymail.qa/oauth/token\n  scopes:\n  - mcp\n  how_to_obtain: Register via POST https://api.proxymail.qa/agent/identity with {\"type\":\"service_auth\",\"login_hint\":\"person@example.com\",\"client_name\":\"…\"}\n    to receive a claim_token, then poll the token endpoint until the person enters the user_code.\n\
  - type: oauth2\n  name: Method 2 browser OAuth (authorization code with PKCE)\n  evidence: 'Grant: authorization code with PKCE (S256), scope mcp, resource https://api.proxymail.qa/mcp.'\n  token_url: https://api.proxymail.qa/oauth/token\n  scopes:\n  - mcp\n  how_to_obtain: Dynamic client registration at https://api.proxymail.qa/oauth/register, then perform the authorization code flow with PKCE; the\n    person signs in via browser and authorizes the app.\ndocs: https://proxymail.qa/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/proxymail-qa/authentication/proxymail-qa-authentication.yml
summary_line: 3 schemes
tags:
- Email
- Testing
- QA
- Disposable
---
