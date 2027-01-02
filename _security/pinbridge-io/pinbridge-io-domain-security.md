---
api_specs:
- filename: pinbridge-io-activity-logs-api-openapi.yml
  format: yaml
  label: PinBridge Activity Logs API
  slug: pinbridge-io-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-activity-logs-api-openapi.yml
- filename: pinbridge-io-analytics-api-openapi.yml
  format: yaml
  label: PinBridge Analytics API
  slug: pinbridge-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-analytics-api-openapi.yml
- filename: pinbridge-io-api-keys-api-openapi.yml
  format: yaml
  label: PinBridge API Keys API
  slug: pinbridge-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-api-keys-api-openapi.yml
- filename: pinbridge-io-assets-api-openapi.yml
  format: yaml
  label: PinBridge Assets API
  slug: pinbridge-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-assets-api-openapi.yml
- filename: pinbridge-io-auth-api-openapi.yml
  format: yaml
  label: PinBridge Auth API
  slug: pinbridge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-auth-api-openapi.yml
- filename: pinbridge-io-billing-api-openapi.yml
  format: yaml
  label: PinBridge Billing API
  slug: pinbridge-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-billing-api-openapi.yml
- filename: pinbridge-io-dashboard-api-openapi.yml
  format: yaml
  label: PinBridge Dashboard API
  slug: pinbridge-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-dashboard-api-openapi.yml
- filename: pinbridge-io-email-preferences-api-openapi.yml
  format: yaml
  label: PinBridge Email Preferences API
  slug: pinbridge-io-email-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-email-preferences-api-openapi.yml
- filename: pinbridge-io-jobs-api-openapi.yml
  format: yaml
  label: PinBridge Jobs API
  slug: pinbridge-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-jobs-api-openapi.yml
- filename: pinbridge-io-link-domains-api-openapi.yml
  format: yaml
  label: PinBridge Link domains API
  slug: pinbridge-io-link-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-link-domains-api-openapi.yml
- filename: pinbridge-io-mcp-api-openapi.yml
  format: yaml
  label: PinBridge MCP API
  slug: pinbridge-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-mcp-api-openapi.yml
- filename: pinbridge-io-pins-api-openapi.yml
  format: yaml
  label: PinBridge Pins API
  slug: pinbridge-io-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pins-api-openapi.yml
- filename: pinbridge-io-pinterest-api-openapi.yml
  format: yaml
  label: PinBridge Pinterest API
  slug: pinbridge-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pinterest-api-openapi.yml
- filename: pinbridge-io-projects-api-openapi.yml
  format: yaml
  label: PinBridge Projects API
  slug: pinbridge-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-projects-api-openapi.yml
- filename: pinbridge-io-rate-limiting-api-openapi.yml
  format: yaml
  label: PinBridge Rate Limiting API
  slug: pinbridge-io-rate-limiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-rate-limiting-api-openapi.yml
- filename: pinbridge-io-schedules-api-openapi.yml
  format: yaml
  label: PinBridge Schedules API
  slug: pinbridge-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-schedules-api-openapi.yml
- filename: pinbridge-io-team-api-openapi.yml
  format: yaml
  label: PinBridge Team API
  slug: pinbridge-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-team-api-openapi.yml
- filename: pinbridge-io-webhooks-api-openapi.yml
  format: yaml
  label: PinBridge Webhooks API
  slug: pinbridge-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pinbridge.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 21:13:56 2027 GMT
  host: pinbridge.io
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 15 21:13:56 2027 GMT
  host: api.pinbridge.io
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PinBridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinBridge, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PinBridge
provider_slug: pinbridge-io
slug: pinbridge-io-domain-security
source_filename: pinbridge-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinbridge.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:13:56 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.pinbridge.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:13:56 2027 GMT\n  hsts: null\ndomains:\n- domain: pinbridge.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinbridge-io/security/pinbridge-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pinterest
- Social Media Publishing
- Automation
- AI Assistant
- E-Commerce
- Agency Tools
---
