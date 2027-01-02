---
anonymous_access: false
api_key_in: []
api_specs:
- filename: evorxa-com-ai-agent-api-openapi.yml
  format: yaml
  label: Evorxa AI Agent API
  slug: evorxa-com-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ai-agent-api-openapi.yml
- filename: evorxa-com-announcements-api-openapi.yml
  format: yaml
  label: Evorxa Announcements API
  slug: evorxa-com-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-announcements-api-openapi.yml
- filename: evorxa-com-authentication-api-openapi.yml
  format: yaml
  label: Evorxa Authentication API
  slug: evorxa-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-authentication-api-openapi.yml
- filename: evorxa-com-catalog-api-openapi.yml
  format: yaml
  label: Evorxa Catalog API
  slug: evorxa-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-catalog-api-openapi.yml
- filename: evorxa-com-ddos-protection-api-openapi.yml
  format: yaml
  label: Evorxa DDoS Protection API
  slug: evorxa-com-ddos-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ddos-protection-api-openapi.yml
- filename: evorxa-com-instances-api-openapi.yml
  format: yaml
  label: Evorxa Instances API
  slug: evorxa-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-instances-api-openapi.yml
- filename: evorxa-com-shield-firewall-visibility-api-openapi.yml
  format: yaml
  label: Evorxa Shield · Firewall & Visibility API
  slug: evorxa-com-shield-firewall-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-shield-firewall-visibility-api-openapi.yml
- filename: evorxa-com-ssh-keys-api-openapi.yml
  format: yaml
  label: Evorxa SSH Keys API
  slug: evorxa-com-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ssh-keys-api-openapi.yml
- filename: evorxa-com-team-api-openapi.yml
  format: yaml
  label: Evorxa Team API
  slug: evorxa-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-team-api-openapi.yml
- filename: evorxa-com-wallet-billing-api-openapi.yml
  format: yaml
  label: Evorxa Wallet & Billing API
  slug: evorxa-com-wallet-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-wallet-billing-api-openapi.yml
- filename: evorxa-com-web-application-firewall-api-openapi.yml
  format: yaml
  label: Evorxa Web Application Firewall API
  slug: evorxa-com-web-application-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-web-application-firewall-api-openapi.yml
auth_types: []
description: Authentication methods for Evorxa API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Evorxa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Evorxa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Evorxa
provider_slug: evorxa-com
scheme_count: 1
schemes:
- evidence: 'The success response is {"access_token", "token_type": "Bearer", "scope"}. Send Authorization: Bearer <access_token> to https://api.evorxa.com/api.'
  flows:
  - custom_grant
  how_to_obtain: Register the agent via POST https://api.evorxa.com/api/agent/identity, then poll the token endpoint with the claim_token.
  name: service_auth
  token_url: https://api.evorxa.com/api/agent/oauth/token
  type: oauth2
slug: evorxa-com-authentication
source_filename: evorxa-com-authentication.yml
source_heading: Authentication Profile
source_url: https://evorxa.com/auth.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://evorxa.com/auth.md\nsources:\n- https://evorxa.com/auth.md\n- https://evorxa.com/solutions/resellers/white-label\ndescription: Authentication methods for Evorxa API\nschemes:\n- type: oauth2\n  name: service_auth\n  evidence: 'The success response is {\"access_token\", \"token_type\": \"Bearer\", \"scope\"}. Send Authorization: Bearer <access_token> to https://api.evorxa.com/api.'\n  flows:\n  - custom_grant\n  token_url: https://api.evorxa.com/api/agent/oauth/token\n  how_to_obtain: Register the agent via POST https://api.evorxa.com/api/agent/identity, then poll the token endpoint with the claim_token.\ndocs: https://evorxa.com/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/evorxa-com/authentication/evorxa-com-authentication.yml
summary_line: 1 scheme
tags:
- VPS
- Hosting
- Game Servers
- DDoS Protection
- AI Agent
- Reseller
- Cloud Compute
---
