---
api_specs:
- filename: thebridge-dev-account-api-openapi.yml
  format: yaml
  label: The Bridge Account API
  slug: thebridge-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-account-api-openapi.yml
- filename: thebridge-dev-admin-api-openapi.yml
  format: yaml
  label: The Bridge Admin API
  slug: thebridge-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-admin-api-openapi.yml
- filename: thebridge-dev-auth-api-openapi.yml
  format: yaml
  label: The Bridge Auth API
  slug: thebridge-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-api-openapi.yml
- filename: thebridge-dev-auth-federation-api-openapi.yml
  format: yaml
  label: The Bridge Auth Federation API
  slug: thebridge-dev-auth-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-auth-federation-api-openapi.yml
- filename: thebridge-dev-cli-workspace-api-openapi.yml
  format: yaml
  label: The Bridge Cli Workspace API
  slug: thebridge-dev-cli-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cli-workspace-api-openapi.yml
- filename: thebridge-dev-cloud-views-api-openapi.yml
  format: yaml
  label: The Bridge Cloud Views API
  slug: thebridge-dev-cloud-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-cloud-views-api-openapi.yml
- filename: thebridge-dev-evalevents-api-openapi.yml
  format: yaml
  label: The Bridge Eval Events API
  slug: thebridge-dev-evalevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-evalevents-api-openapi.yml
- filename: thebridge-dev-event-log-api-openapi.yml
  format: yaml
  label: The Bridge Event Log API
  slug: thebridge-dev-event-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-event-log-api-openapi.yml
- filename: thebridge-dev-internal-api-openapi.yml
  format: yaml
  label: The Bridge Internal API
  slug: thebridge-dev-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-internal-api-openapi.yml
- filename: thebridge-dev-mcp-api-openapi.yml
  format: yaml
  label: The Bridge MCP API
  slug: thebridge-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-mcp-api-openapi.yml
- filename: thebridge-dev-realtime-api-openapi.yml
  format: yaml
  label: The Bridge Realtime API
  slug: thebridge-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-realtime-api-openapi.yml
- filename: thebridge-dev-session-api-openapi.yml
  format: yaml
  label: The Bridge Session API
  slug: thebridge-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-session-api-openapi.yml
- filename: thebridge-dev-tracking-api-openapi.yml
  format: yaml
  label: The Bridge Tracking API
  slug: thebridge-dev-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebridge-dev/openapi/thebridge-dev-tracking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thebridge.dev
  spf: false
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: thebridge.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Bridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Bridge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: The Bridge
provider_slug: thebridge-dev
slug: thebridge-dev-domain-security
source_filename: thebridge-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thebridge.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: thebridge.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thebridge-dev/security/thebridge-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Authentication
- Payments
- Subscription
- Feature Flags
- Developer Platform
---
