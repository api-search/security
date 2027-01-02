---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ezolabs-net-accounts-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Accounts API
  slug: ezolabs-net-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-accounts-api-openapi.yml
- filename: ezolabs-net-billing-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Billing API
  slug: ezolabs-net-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-billing-api-openapi.yml
- filename: ezolabs-net-byok-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) BYOK API
  slug: ezolabs-net-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-byok-api-openapi.yml
- filename: ezolabs-net-gpu-pods-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) GPU pods API
  slug: ezolabs-net-gpu-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-gpu-pods-api-openapi.yml
- filename: ezolabs-net-keys-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Keys API
  slug: ezolabs-net-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-keys-api-openapi.yml
- filename: ezolabs-net-operations-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Operations API
  slug: ezolabs-net-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-operations-api-openapi.yml
- filename: ezolabs-net-providers-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Providers API
  slug: ezolabs-net-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-providers-api-openapi.yml
- filename: ezolabs-net-quotes-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Quotes API
  slug: ezolabs-net-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-quotes-api-openapi.yml
- filename: ezolabs-net-sandboxes-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Sandboxes API
  slug: ezolabs-net-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-sandboxes-api-openapi.yml
- filename: ezolabs-net-status-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Status API
  slug: ezolabs-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-status-api-openapi.yml
- filename: ezolabs-net-supply-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Supply API
  slug: ezolabs-net-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-supply-api-openapi.yml
- filename: ezolabs-net-usage-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Usage API
  slug: ezolabs-net-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezolabs-net/openapi/ezolabs-net-usage-api-openapi.yml
auth_types: []
description: Authentication methods for rent.dev
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) Authentication
name_suffix: Authentication
oauth_flows: []
overview: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EZO Labs Inc. (superbot, rent.dev, pokayoke, make.fun)
provider_slug: ezolabs-net
scheme_count: 1
schemes:
- evidence: 'An agent that has bound an Ed25519 key can trade a signed assertion for an access token, with no API key in the request:'
  flows:
  - client_credentials
  how_to_obtain: Create an Ed25519 key bound to the account, then generate a JWT assertion signed with that key and POST to the token endpoint.
  name: Client Credentials JWT
  token_url: https://auth.rent.dev/oauth/token
  type: oauth2
slug: ezolabs-net-authentication
source_filename: ezolabs-net-authentication.yml
source_heading: Authentication Profile
source_url: https://rent.dev/auth.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rent.dev/auth.md\nsources:\n- https://rent.dev/auth.md\n- https://rent.dev/docs/agents.md\n- https://rent.dev/SKILL.md\n- https://rent.dev/docs/agents\ndescription: Authentication methods for rent.dev\nschemes:\n- type: oauth2\n  name: Client Credentials JWT\n  evidence: 'An agent that has bound an Ed25519 key can trade a signed assertion for an access token, with no API key in the request:'\n  flows:\n  - client_credentials\n  token_url: https://auth.rent.dev/oauth/token\n  how_to_obtain: Create an Ed25519 key bound to the account, then generate a JWT assertion signed with that key and POST to the token endpoint.\ndocs: https://rent.dev/auth.md\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/ezolabs-net/authentication/ezolabs-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Agents
- Platform
- Developer Tools
---
