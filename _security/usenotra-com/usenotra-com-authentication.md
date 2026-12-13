---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usenotra-com-agent-api-openapi.yml
  format: yaml
  label: Notra Agent API
  slug: usenotra-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-agent-api-openapi.yml
- filename: usenotra-com-autopilot-api-openapi.yml
  format: yaml
  label: Notra Autopilot API
  slug: usenotra-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-autopilot-api-openapi.yml
- filename: usenotra-com-autopilot-outreach-api-openapi.yml
  format: yaml
  label: Notra Autopilot outreach API
  slug: usenotra-com-autopilot-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-autopilot-outreach-api-openapi.yml
- filename: usenotra-com-chats-api-openapi.yml
  format: yaml
  label: Notra Chats API
  slug: usenotra-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-chats-api-openapi.yml
- filename: usenotra-com-content-api-openapi.yml
  format: yaml
  label: Notra Content API
  slug: usenotra-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-content-api-openapi.yml
- filename: usenotra-com-discovery-api-openapi.yml
  format: yaml
  label: Notra Discovery API
  slug: usenotra-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-discovery-api-openapi.yml
- filename: usenotra-com-event-triggers-api-openapi.yml
  format: yaml
  label: Notra Event Triggers API
  slug: usenotra-com-event-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-event-triggers-api-openapi.yml
- filename: usenotra-com-feedback-api-openapi.yml
  format: yaml
  label: Notra Feedback API
  slug: usenotra-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-feedback-api-openapi.yml
- filename: usenotra-com-geo-api-openapi.yml
  format: yaml
  label: Notra GEO API
  slug: usenotra-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-geo-api-openapi.yml
- filename: usenotra-com-schedules-api-openapi.yml
  format: yaml
  label: Notra Schedules API
  slug: usenotra-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-schedules-api-openapi.yml
- filename: usenotra-com-sites-api-openapi.yml
  format: yaml
  label: Notra Sites API
  slug: usenotra-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-sites-api-openapi.yml
- filename: usenotra-com-skills-api-openapi.yml
  format: yaml
  label: Notra Skills API
  slug: usenotra-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-skills-api-openapi.yml
- filename: usenotra-com-webhooks-api-openapi.yml
  format: yaml
  label: Notra Webhooks API
  slug: usenotra-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenotra-com/openapi/usenotra-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Notra API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Notra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Notra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Notra
provider_slug: usenotra-com
scheme_count: 1
schemes:
- evidence: Every endpoint except GET /v1/status and the public feedback URL ( POST /v1/feedback/{organizationSlug} ) requires a bearer credential in the Authorization header.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: usenotra-com-authentication
source_filename: usenotra-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.usenotra.com/showcase/better-auth/mcp-cli-and-oauth-hardening.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.usenotra.com/showcase/better-auth/mcp-cli-and-oauth-hardening.md\nsources:\n- https://www.usenotra.com/showcase/better-auth/mcp-cli-and-oauth-hardening.md\n- https://www.usenotra.com/showcase/better-auth/otp-race-fix-api-keys-and-d1-support.md\n- https://www.usenotra.com/docs/api/authentication\n- https://www.usenotra.com/docs/api-reference/feedback/submit-feedback-with-an-api-key\ndescription: Authentication schemes for Notra API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every endpoint except GET /v1/status and the public feedback URL ( POST /v1/feedback/{organizationSlug} ) requires a bearer credential\n    in the Authorization header.\n  location: header\n  header: Authorization\nnote: The documentation does not provide OAuth flow URLs, scopes, or credential acquisition details.\ndocs: https://www.usenotra.com/showcase/better-auth/mcp-cli-and-oauth-hardening.md\n"
source_yaml_url: https://artifacts.apis.io/usenotra-com/authentication/usenotra-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Visibility
- Marketing
- Analytics
- Software-as-a-Service
---
