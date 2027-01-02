---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vorflux-openapi-generated.yml
  format: yaml
  label: Vorflux REST API
  slug: vorflux-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorflux/openapi/_ae-authored/vorflux-openapi-generated.yml
auth_types: []
description: 'Authentication Include your API key as a Bearer token in every request: http Authorization: Bearer vfx_sk_YOUR_API_KEY'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vorflux Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vorflux declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vorflux
provider_slug: vorflux
scheme_count: 1
schemes:
- evidence: 'Authentication Include your API key as a Bearer token in every request: http Authorization: Bearer vfx_sk_YOUR_API_KEY'
  expiry: optional expiresAt (RFC 3339) on key creation; MCP access keys expire after 90 days
  header: Authorization
  how_to_obtain: Create an API key under Settings → API in the Vorflux dashboard (or POST /v1/apikeys).
  key_prefix: vfx_sk_
  key_types:
  - PERSONAL (acts as you; requires active account membership)
  - SERVICE_ACCOUNT (acts as the account system user; for CI/CD and automation)
  location: header
  name: API Key
  permissions:
  - sessions:read
  - sessions:write
  - batch:read
  - batch:write
  revocation: Revoke under Settings → API; the key stops working immediately.
  type: http-bearer
slug: vorflux-authentication
source_filename: vorflux-authentication.yml
source_heading: Authentication Profile
source_url: https://vorflux.com/docs/secrets
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vorflux.com/docs/api\nsources:\n- https://vorflux.com/docs/secrets\n- https://vorflux.com/docs/machine-setup\n- https://vorflux.com/docs/api\n- https://vorflux.com/docs/enterprise/byoc/aws-onboarding\ndescription: 'Authentication Include your API key as a Bearer token in every request: http Authorization: Bearer vfx_sk_YOUR_API_KEY'\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authentication Include your API key as a Bearer token in every request: http Authorization: Bearer vfx_sk_YOUR_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings → API in the Vorflux dashboard (or POST /v1/apikeys).\n  key_prefix: vfx_sk_\n  key_types:\n  - PERSONAL (acts as you; requires active account membership)\n  - SERVICE_ACCOUNT (acts as the account system user; for CI/CD and automation)\n  permissions:\n  - sessions:read\n\
  \  - sessions:write\n  - batch:read\n  - batch:write\n  expiry: optional expiresAt (RFC 3339) on key creation; MCP access keys expire after 90 days\n  revocation: Revoke under Settings → API; the key stops working immediately.\ndocs: https://vorflux.com/docs/api\n"
source_yaml_url: https://artifacts.apis.io/vorflux/authentication/vorflux-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Software Engineering
- Developer Tools
- Code Review
- Pull Requests
- MCP
- Automation
---
