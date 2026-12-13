---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrip-dev-assets-api-openapi.yml
  format: yaml
  label: Scrip Assets API
  slug: scrip-dev-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-assets-api-openapi.yml
- filename: scrip-dev-automations-api-openapi.yml
  format: yaml
  label: Scrip Automations API
  slug: scrip-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-automations-api-openapi.yml
- filename: scrip-dev-events-api-openapi.yml
  format: yaml
  label: Scrip Events API
  slug: scrip-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-events-api-openapi.yml
- filename: scrip-dev-folders-api-openapi.yml
  format: yaml
  label: Scrip Folders API
  slug: scrip-dev-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-folders-api-openapi.yml
- filename: scrip-dev-fulfillment-accounts-api-openapi.yml
  format: yaml
  label: Scrip Fulfillment Accounts API
  slug: scrip-dev-fulfillment-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-fulfillment-accounts-api-openapi.yml
- filename: scrip-dev-groups-api-openapi.yml
  format: yaml
  label: Scrip Groups API
  slug: scrip-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-groups-api-openapi.yml
- filename: scrip-dev-journal-entries-api-openapi.yml
  format: yaml
  label: Scrip Journal Entries API
  slug: scrip-dev-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-journal-entries-api-openapi.yml
- filename: scrip-dev-participants-api-openapi.yml
  format: yaml
  label: Scrip Participants API
  slug: scrip-dev-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-participants-api-openapi.yml
- filename: scrip-dev-programs-api-openapi.yml
  format: yaml
  label: Scrip Programs API
  slug: scrip-dev-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-programs-api-openapi.yml
- filename: scrip-dev-redemptions-api-openapi.yml
  format: yaml
  label: Scrip Redemptions API
  slug: scrip-dev-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-redemptions-api-openapi.yml
- filename: scrip-dev-reporting-api-openapi.yml
  format: yaml
  label: Scrip Reporting API
  slug: scrip-dev-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reporting-api-openapi.yml
- filename: scrip-dev-reward-sources-api-openapi.yml
  format: yaml
  label: Scrip Reward Sources API
  slug: scrip-dev-reward-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reward-sources-api-openapi.yml
- filename: scrip-dev-rewards-api-openapi.yml
  format: yaml
  label: Scrip Rewards API
  slug: scrip-dev-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rewards-api-openapi.yml
- filename: scrip-dev-rules-api-openapi.yml
  format: yaml
  label: Scrip Rules API
  slug: scrip-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rules-api-openapi.yml
- filename: scrip-dev-tiers-api-openapi.yml
  format: yaml
  label: Scrip Tiers API
  slug: scrip-dev-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-tiers-api-openapi.yml
- filename: scrip-dev-transfers-api-openapi.yml
  format: yaml
  label: Scrip Transfers API
  slug: scrip-dev-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-transfers-api-openapi.yml
- filename: scrip-dev-webhook-events-api-openapi.yml
  format: yaml
  label: Scrip Webhook events API
  slug: scrip-dev-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhook-events-api-openapi.yml
- filename: scrip-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scrip Webhooks API
  slug: scrip-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhooks-api-openapi.yml
- filename: scrip-dev-rulesets-api-openapi.yml
  format: yaml
  label: Scrip Rulesets API
  slug: scrip-dev-rulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rulesets-api-openapi.yml
auth_types: []
description: Every REST API request requires an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scrip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrip declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scrip
provider_slug: scrip-dev
scheme_count: 1
schemes:
- evidence: 'Set `SCRIP_API_URL` and `SCRIP_API_KEY` for the environment you are calling, and pass your key as a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create and manage API keys in the dashboard under Developers > API keys.
  location: header
  name: Bearer token
  type: http-bearer
slug: scrip-dev-authentication
source_filename: scrip-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scrip.dev/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scrip.dev/authentication.md\nsources:\n- https://docs.scrip.dev/authentication.md\n- https://docs.scrip.dev/quickstart.md\ndescription: Every REST API request requires an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Set `SCRIP_API_URL` and `SCRIP_API_KEY` for the environment you are calling, and pass your key as a Bearer token in the `Authorization`\n    header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage API keys in the dashboard under Developers > API keys.\ndocs: https://docs.scrip.dev/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/scrip-dev/authentication/scrip-dev-authentication.yml
summary_line: 1 scheme
tags:
- Rewards
- Loyalty
- Fintech
- Platform
---
