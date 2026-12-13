---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usagemax-com-agent-protocols-api-openapi.yml
  format: yaml
  label: UsageMax Agent protocols API
  slug: usagemax-com-agent-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-agent-protocols-api-openapi.yml
- filename: usagemax-com-cli-ingestion-api-openapi.yml
  format: yaml
  label: UsageMax CLI ingestion API
  slug: usagemax-com-cli-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-cli-ingestion-api-openapi.yml
- filename: usagemax-com-delegated-oauth-api-openapi.yml
  format: yaml
  label: UsageMax Delegated OAuth API
  slug: usagemax-com-delegated-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-delegated-oauth-api-openapi.yml
- filename: usagemax-com-private-gateway-api-openapi.yml
  format: yaml
  label: UsageMax Private gateway API
  slug: usagemax-com-private-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-private-gateway-api-openapi.yml
- filename: usagemax-com-public-reads-api-openapi.yml
  format: yaml
  label: UsageMax Public reads API
  slug: usagemax-com-public-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usagemax-com/openapi/usagemax-com-public-reads-api-openapi.yml
auth_types: []
description: Authentication methods published for UsageMax
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UsageMax Authentication
name_suffix: Authentication
oauth_flows: []
overview: UsageMax declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UsageMax
provider_slug: usagemax-com
scheme_count: 2
schemes:
- authorize_url: https://wholesome-car-48.authkit.app/oauth2/authorize
  evidence: The authorization server is the WorkOS AuthKit environment at `https://wholesome-car-48.authkit.app`.
  flows:
  - authorization_code
  - device_code
  how_to_obtain: Register a WorkOS Connect application, then use the standard OAuth authorization‑code flow (or device‑code flow) to obtain a JWT access token from the token endpoint.
  name: WorkOS Connect
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - usage:read
  - data:export
  - telemetry:write
  - outcomes:write
  type: oauth2
- evidence: 'For collector writes, send the token in an HTTPS header and include the stable installation identifier:'
  header: Authorization
  how_to_obtain: Create a one‑use link code in the UsageMax account UI, run `usagemax link <one‑use-code>` which returns a write‑only token prefixed with `umx_` bound to the installation.
  location: header
  name: collector token
  type: http-bearer
slug: usagemax-com-authentication
source_filename: usagemax-com-authentication.yml
source_heading: Authentication Profile
source_url: https://usagemax.com/auth.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://usagemax.com/auth.md\nsources:\n- https://usagemax.com/auth.md\n- https://usagemax.com/.well-known/oauth-protected-resource\n- https://usagemax.com/.well-known/oauth-authorization-server\n- https://docs.usagemax.com/quickstart\ndescription: Authentication methods published for UsageMax\nschemes:\n- type: oauth2\n  name: WorkOS Connect\n  evidence: The authorization server is the WorkOS AuthKit environment at `https://wholesome-car-48.authkit.app`.\n  flows:\n  - authorization_code\n  - device_code\n  authorize_url: https://wholesome-car-48.authkit.app/oauth2/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - usage:read\n  - data:export\n  - telemetry:write\n  - outcomes:write\n  how_to_obtain: Register a WorkOS Connect application, then use the standard OAuth authorization‑code flow (or device‑code flow) to obtain a\n    JWT access token from\
  \ the token endpoint.\n- type: http-bearer\n  name: collector token\n  evidence: 'For collector writes, send the token in an HTTPS header and include the stable installation identifier:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a one‑use link code in the UsageMax account UI, run `usagemax link <one‑use-code>` which returns a write‑only token prefixed\n    with `umx_` bound to the installation.\ndocs: https://usagemax.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/usagemax-com/authentication/usagemax-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Software-as-a-Service
- Analytics
- Software Usage
- DevOps
---
