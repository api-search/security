---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deskcrew-io-app-api-openapi.yml
  format: yaml
  label: DeskCrew App API
  slug: deskcrew-io-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-app-api-openapi.yml
- filename: deskcrew-io-billing-api-openapi.yml
  format: yaml
  label: DeskCrew Billing API
  slug: deskcrew-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-billing-api-openapi.yml
- filename: deskcrew-io-bounties-api-openapi.yml
  format: yaml
  label: DeskCrew Bounties API
  slug: deskcrew-io-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-bounties-api-openapi.yml
- filename: deskcrew-io-changelog-api-openapi.yml
  format: yaml
  label: DeskCrew Changelog API
  slug: deskcrew-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-changelog-api-openapi.yml
- filename: deskcrew-io-changes-api-openapi.yml
  format: yaml
  label: DeskCrew Changes API
  slug: deskcrew-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-changes-api-openapi.yml
- filename: deskcrew-io-customers-api-openapi.yml
  format: yaml
  label: DeskCrew Customers API
  slug: deskcrew-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-customers-api-openapi.yml
- filename: deskcrew-io-devices-api-openapi.yml
  format: yaml
  label: DeskCrew Devices API
  slug: deskcrew-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-devices-api-openapi.yml
- filename: deskcrew-io-errors-api-openapi.yml
  format: yaml
  label: DeskCrew Errors API
  slug: deskcrew-io-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-errors-api-openapi.yml
- filename: deskcrew-io-issues-api-openapi.yml
  format: yaml
  label: DeskCrew Issues API
  slug: deskcrew-io-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-issues-api-openapi.yml
- filename: deskcrew-io-kb-api-openapi.yml
  format: yaml
  label: DeskCrew Kb API
  slug: deskcrew-io-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-kb-api-openapi.yml
- filename: deskcrew-io-me-api-openapi.yml
  format: yaml
  label: DeskCrew Me API
  slug: deskcrew-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-me-api-openapi.yml
- filename: deskcrew-io-paid-agent-tools-api-openapi.yml
  format: yaml
  label: DeskCrew Paid agent tools API
  slug: deskcrew-io-paid-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-paid-agent-tools-api-openapi.yml
- filename: deskcrew-io-tickets-api-openapi.yml
  format: yaml
  label: DeskCrew Tickets API
  slug: deskcrew-io-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-tickets-api-openapi.yml
- filename: deskcrew-io-webhooks-api-openapi.yml
  format: yaml
  label: DeskCrew Webhooks API
  slug: deskcrew-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-webhooks-api-openapi.yml
- filename: deskcrew-io-change-feed-api-openapi.yml
  format: yaml
  label: DeskCrew Change feed API
  slug: deskcrew-io-change-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-change-feed-api-openapi.yml
- filename: deskcrew-io-deskcrew-apps-api-openapi.yml
  format: yaml
  label: DeskCrew DeskCrew apps API
  slug: deskcrew-io-deskcrew-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-deskcrew-apps-api-openapi.yml
- filename: deskcrew-io-error-reports-api-openapi.yml
  format: yaml
  label: DeskCrew Error reports API
  slug: deskcrew-io-error-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-error-reports-api-openapi.yml
- filename: deskcrew-io-feedback-api-openapi.yml
  format: yaml
  label: DeskCrew Feedback API
  slug: deskcrew-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-feedback-api-openapi.yml
- filename: deskcrew-io-help-articles-api-openapi.yml
  format: yaml
  label: DeskCrew Help articles API
  slug: deskcrew-io-help-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-help-articles-api-openapi.yml
- filename: deskcrew-io-rewards-api-openapi.yml
  format: yaml
  label: DeskCrew Rewards API
  slug: deskcrew-io-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskcrew-io/openapi/deskcrew-io-rewards-api-openapi.yml
auth_types: []
description: DeskCrew uses the x402 payment protocol where clients authenticate by signing a payment authorization with their wallet and sending it in the X-PAYMENT header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DeskCrew Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeskCrew declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DeskCrew
provider_slug: deskcrew-io
scheme_count: 1
schemes:
- evidence: The whole handshake is standard x402, nothing DeskCrew-specific to integrate.
  header: X-PAYMENT
  how_to_obtain: Generate a wallet (e.g., via the CLI) and sign a USDC transferWithAuthorization for the quoted terms; the signature is placed in the X-PAYMENT header.
  location: header
  name: x402 wallet signature
  type: other
slug: deskcrew-io-authentication
source_filename: deskcrew-io-authentication.yml
source_heading: Authentication Profile
source_url: https://deskcrew.io/agents
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://deskcrew.io/agents\nsources:\n- https://deskcrew.io/agents\ndescription: DeskCrew uses the x402 payment protocol where clients authenticate by signing a payment authorization with their wallet and sending\n  it in the X-PAYMENT header.\nschemes:\n- type: other\n  name: x402 wallet signature\n  evidence: The whole handshake is standard x402, nothing DeskCrew-specific to integrate.\n  location: header\n  header: X-PAYMENT\n  how_to_obtain: Generate a wallet (e.g., via the CLI) and sign a USDC transferWithAuthorization for the quoted terms; the signature is placed\n    in the X-PAYMENT header.\nnote: No apiKey, oauth2, http-bearer, http-basic, jwt, hmac, or mtls schemes are documented.\ndocs: https://deskcrew.io/agents\n"
source_yaml_url: https://artifacts.apis.io/deskcrew-io/authentication/deskcrew-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Help Desk
- AI Agents
- MCP
- Support
---
