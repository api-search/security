---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postfleet-ai-comprehend-api-openapi.yml
  format: yaml
  label: Postfleet Comprehend API
  slug: postfleet-ai-comprehend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-comprehend-api-openapi.yml
- filename: postfleet-ai-domains-api-openapi.yml
  format: yaml
  label: Postfleet Domains API
  slug: postfleet-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-domains-api-openapi.yml
- filename: postfleet-ai-drafts-api-openapi.yml
  format: yaml
  label: Postfleet Drafts API
  slug: postfleet-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-drafts-api-openapi.yml
- filename: postfleet-ai-mailboxes-api-openapi.yml
  format: yaml
  label: Postfleet Mailboxes API
  slug: postfleet-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-mailboxes-api-openapi.yml
- filename: postfleet-ai-messages-api-openapi.yml
  format: yaml
  label: Postfleet Messages API
  slug: postfleet-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-messages-api-openapi.yml
- filename: postfleet-ai-send-api-openapi.yml
  format: yaml
  label: Postfleet Send API
  slug: postfleet-ai-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-send-api-openapi.yml
auth_types: []
description: Authentication & key scoping
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Postfleet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postfleet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Postfleet
provider_slug: postfleet-ai
scheme_count: 1
schemes:
- evidence: Every /api/v1/ request authenticates with a bearer API key.
  header: Authorization
  how_to_obtain: Keys are created and revoked in the dashboard; the quickstart walks through issuing your first one.
  location: header
  name: Bearer API key
  type: http-bearer
slug: postfleet-ai-authentication
source_filename: postfleet-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://postfleet.ai/docs/auth
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postfleet.ai/docs/auth\nsources:\n- https://postfleet.ai/docs/auth\n- https://postfleet.ai/docs/quickstart\n- https://postfleet.ai/docs/auth/raw\n- https://postfleet.ai/docs/mcp\ndescription: Authentication & key scoping\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: Every /api/v1/ request authenticates with a bearer API key.\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created and revoked in the dashboard; the quickstart walks through issuing your first one.\ndocs: https://postfleet.ai/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/postfleet-ai/authentication/postfleet-ai-authentication.yml
summary_line: 1 scheme
tags:
- Email Infrastructure
- AI Agents
- JSON Extraction
- Developer Tools
---
