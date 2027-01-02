---
api_specs:
- filename: 1322-io-accounts-api-openapi.yml
  format: yaml
  label: 1322 Monitors Accounts API
  slug: 1322-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-accounts-api-openapi.yml
- filename: 1322-io-client-api-openapi.yml
  format: yaml
  label: 1322 Monitors Client API
  slug: 1322-io-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-client-api-openapi.yml
- filename: 1322-io-dashboard-api-openapi.yml
  format: yaml
  label: 1322 Monitors Dashboard API
  slug: 1322-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-dashboard-api-openapi.yml
- filename: 1322-io-docs-api-openapi.yml
  format: yaml
  label: 1322 Monitors Docs API
  slug: 1322-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-docs-api-openapi.yml
- filename: 1322-io-health-api-openapi.yml
  format: yaml
  label: 1322 Monitors Health API
  slug: 1322-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-health-api-openapi.yml
- filename: 1322-io-limits-api-openapi.yml
  format: yaml
  label: 1322 Monitors Limits API
  slug: 1322-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-limits-api-openapi.yml
- filename: 1322-io-list-api-openapi.yml
  format: yaml
  label: 1322 Monitors List API
  slug: 1322-io-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-list-api-openapi.yml
- filename: 1322-io-media-api-openapi.yml
  format: yaml
  label: 1322 Monitors Media API
  slug: 1322-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-media-api-openapi.yml
- filename: 1322-io-monitoring-api-openapi.yml
  format: yaml
  label: 1322 Monitors Monitoring API
  slug: 1322-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-monitoring-api-openapi.yml
- filename: 1322-io-openapi-json-api-openapi.yml
  format: yaml
  label: 1322 Monitors Openapi.json API
  slug: 1322-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-openapi-json-api-openapi.yml
- filename: 1322-io-status-api-openapi.yml
  format: yaml
  label: 1322 Monitors Status API
  slug: 1322-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-status-api-openapi.yml
- filename: 1322-io-system-api-openapi.yml
  format: yaml
  label: 1322 Monitors System API
  slug: 1322-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-system-api-openapi.yml
- filename: 1322-io-track-api-openapi.yml
  format: yaml
  label: 1322 Monitors Track API
  slug: 1322-io-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-track-api-openapi.yml
- filename: 1322-io-untrack-api-openapi.yml
  format: yaml
  label: 1322 Monitors Untrack API
  slug: 1322-io-untrack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-untrack-api-openapi.yml
- filename: 1322-io-ws-api-openapi.yml
  format: yaml
  label: 1322 Monitors Ws API
  slug: 1322-io-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-ws-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 1322.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 05:29:02 2027 GMT
  host: 1322.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 1322 Monitors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1322 Monitors, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 1322 Monitors
provider_slug: 1322-io
slug: 1322-io-domain-security
source_filename: 1322-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1322.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:29:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 1322.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1322-io/security/1322-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Monitoring
- News Monitoring
- Real-Time API
- WebSocket
- Webhook
- Trading Bots
- Media Monitoring
- MCP
---
