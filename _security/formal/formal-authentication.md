---
anonymous_access: false
api_key_in: []
api_specs:
- filename: formal-api-openapi-generated.yml
  format: yaml
  label: Formal api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-api-openapi-generated.yml
- filename: formal-api-reference-openapi-generated.yml
  format: yaml
  label: Formal api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-api-reference-openapi-generated.yml
- filename: formal-guides-openapi-generated.yml
  format: yaml
  label: Formal guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-guides-openapi-generated.yml
auth_types: []
description: Authentication methods for Formal Endpoint
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Formal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Formal
provider_slug: formal
scheme_count: 2
schemes:
- evidence: Use OIDC when the Formal Endpoint should authenticate as a machine identity.
  name: OIDC
  type: oauth2
- evidence: Use an API key when the Formal Endpoint should skip the browser login flow.
  how_to_obtain: Create an API key in the Formal Control Plane and set the FORMAL_API_KEY environment variable.
  name: API Key
  type: apiKey
slug: formal-authentication
source_filename: formal-authentication.yml
source_heading: Authentication Profile
source_url: https://www.formal.ai/docs/guides/client-apps/oidc
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.formal.ai/docs/guides/client-apps/oidc\nsources:\n- https://www.formal.ai/docs/guides/client-apps/oidc\n- https://www.formal.ai/docs/guides/example-use-cases/keep-stripe-api-keys-off-laptops\n- https://www.formal.ai/docs/guides/example-use-cases/cloud-agent-credential-forwarding\n- https://www.formal.ai/docs/guides/example-use-cases/seal-claude-code-oauth-tokens\ndescription: Authentication methods for Formal Endpoint\nschemes:\n- type: oauth2\n  name: OIDC\n  evidence: Use OIDC when the Formal Endpoint should authenticate as a machine identity.\n- type: apiKey\n  name: API Key\n  evidence: Use an API key when the Formal Endpoint should skip the browser login flow.\n  how_to_obtain: Create an API key in the Formal Control Plane and set the FORMAL_API_KEY environment variable.\ndocs: https://www.formal.ai/docs/guides/client-apps/oidc\n"
source_yaml_url: https://artifacts.apis.io/formal/authentication/formal-authentication.yml
summary_line: 2 schemes
tags:
- Network Security
- Privileged Access Management
- AI Agent Security
- Secure Web Gateway
- Policy as Code
- Identity and Access Management
---
