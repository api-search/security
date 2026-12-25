---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: goplasmatic-io-audit-api-openapi.yml
  format: yaml
  label: Plasmatic Audit API
  slug: goplasmatic-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-audit-api-openapi.yml
- filename: goplasmatic-io-backups-api-openapi.yml
  format: yaml
  label: Plasmatic Backups API
  slug: goplasmatic-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-backups-api-openapi.yml
- filename: goplasmatic-io-cache-api-openapi.yml
  format: yaml
  label: Plasmatic Cache API
  slug: goplasmatic-io-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-cache-api-openapi.yml
- filename: goplasmatic-io-circuit-breakers-api-openapi.yml
  format: yaml
  label: Plasmatic Circuit Breakers API
  slug: goplasmatic-io-circuit-breakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-circuit-breakers-api-openapi.yml
- filename: goplasmatic-io-connections-api-openapi.yml
  format: yaml
  label: Plasmatic Connections API
  slug: goplasmatic-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-connections-api-openapi.yml
- filename: goplasmatic-io-cron-api-openapi.yml
  format: yaml
  label: Plasmatic Cron API
  slug: goplasmatic-io-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-cron-api-openapi.yml
- filename: goplasmatic-io-data-api-openapi.yml
  format: yaml
  label: Plasmatic Data API
  slug: goplasmatic-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-data-api-openapi.yml
- filename: goplasmatic-io-deployments-api-openapi.yml
  format: yaml
  label: Plasmatic Deployments API
  slug: goplasmatic-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-deployments-api-openapi.yml
- filename: goplasmatic-io-engine-api-openapi.yml
  format: yaml
  label: Plasmatic Engine API
  slug: goplasmatic-io-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-engine-api-openapi.yml
- filename: goplasmatic-io-functions-api-openapi.yml
  format: yaml
  label: Plasmatic Functions API
  slug: goplasmatic-io-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-functions-api-openapi.yml
- filename: goplasmatic-io-operational-api-openapi.yml
  format: yaml
  label: Plasmatic Operational API
  slug: goplasmatic-io-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-operational-api-openapi.yml
- filename: goplasmatic-io-providers-api-openapi.yml
  format: yaml
  label: Plasmatic Providers API
  slug: goplasmatic-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-providers-api-openapi.yml
- filename: goplasmatic-io-trace-dlq-api-openapi.yml
  format: yaml
  label: Plasmatic Trace DLQ API
  slug: goplasmatic-io-trace-dlq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-trace-dlq-api-openapi.yml
- filename: goplasmatic-io-traces-api-openapi.yml
  format: yaml
  label: Plasmatic Traces API
  slug: goplasmatic-io-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-traces-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plasmatic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plasmatic secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Plasmatic
provider_slug: goplasmatic-io
scheme_count: 2
schemes:
- description: Alternative to `admin_bearer`, active when `admin_auth.header` names a header other than `Authorization`. The raw key is sent as that header's value with no `Bearer ` prefix. `X-API-Key` is the conventional choice and is what this document shows, but the header name is deployment-specific — substitute whatever `admin_auth.header` is set to. Exactly one of the two schemes is live at a time; they ar
  in: header
  name: admin_api_key
  parameter: X-API-Key
  sources:
  - openapi/goplasmatic-io-openapi.yml
  type: apiKey
- description: 'Admin API key presented as `Authorization: Bearer <key>` — the default. Enforced on `/api/v2/admin/*`, `/metrics`, and `/api/v2/admin/traces*` whenever `admin_auth.enabled` is true, which the shipped Helm chart and HA compose files set. Keys come from `admin_auth.api_keys`, either in plaintext or as `sha256:<64-hex>` digests. The data plane (`POST /api/v2/data/{channel}`) is not covered by this sc'
  name: admin_bearer
  scheme: bearer
  sources:
  - openapi/goplasmatic-io-openapi.yml
  type: http
slug: goplasmatic-io-authentication
source_filename: goplasmatic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.goplasmatic.io/operate/security.html\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: admin_api_key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Alternative to `admin_bearer`, active when `admin_auth.header` names a header other than `Authorization`.\n    The raw key is sent as that header's value with no `Bearer ` prefix. `X-API-Key` is the conventional choice\n    and is what this document shows, but the header name is deployment-specific — substitute whatever `admin_auth.header`\n    is set to. Exactly one of the two schemes is live at a time; they ar\n  sources:\n  - openapi/goplasmatic-io-openapi.yml\n- name: admin_bearer\n  type: http\n  scheme: bearer\n  description: 'Admin API key presented as `Authorization: Bearer <key>` — the default. Enforced on `/api/v2/admin/*`,\n    `/metrics`, and `/api/v2/admin/traces*` whenever `admin_auth.enabled`\
  \ is true, which the shipped Helm chart\n    and HA compose files set. Keys come from `admin_auth.api_keys`, either in plaintext or as `sha256:<64-hex>`\n    digests. The data plane (`POST /api/v2/data/{channel}`) is not covered by this sc'\n  sources:\n  - openapi/goplasmatic-io-openapi.yml\ndocs: https://docs.goplasmatic.io/operate/security.html\nadmin_plane:\n  enabled_by_default: false\n  note: Until you enable [admin_auth] , /api/v2/admin/** and /metrics (on the main listener) are unauthenticated.\n    In ORION_ENVIRONMENT=production , Orion refuses to boot unless admin_auth.enabled = true with at least one strong\n    key.\n  read_only_keys: admin_auth.read_only_api_keys permit GET/HEAD and side-effect-free validation routes; mutating\n    routes return 403\n  key_storage: sha256:<hex> digests supported\n  lockout: 5 consecutive failures -> exponential backoff up to 30 seconds per client IP\ndata_plane:\n  note: admin_auth protects only /api/v2/admin/** . Every data-plane channel\
  \ is open unless it configures config.auth.\n  modes:\n  - name: api_key\n    description: Constant-time comparison against the SHA-256 digest of each accepted key (env:// or vault:// locators)\n  - name: hmac\n    description: SHA-1/SHA-256/SHA-512 signature verification; presets for Stripe, GitHub, Shopify, Slack, Zoom,\n      and Webex webhooks\n  - name: jwt\n    description: Bearer tokens verified against static keys or a remote JWKS endpoint; combine with oauth2_login\n      for OIDC relying-party browser sign-in\nasync_trace_token: 'Async results are read with x-trace-token: <trace_token> header (or an admin key)'\n"
source_yaml_url: https://artifacts.apis.io/goplasmatic-io/authentication/goplasmatic-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Services Runtime
- Workflows
- Webhooks
- Rust
- Open Source
- AI Assisted Development
- Low Code
---
