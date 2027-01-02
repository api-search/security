---
api_specs:
- filename: apitoolkit-metrics-api-openapi.yml
  format: yaml
  label: APIToolkit (Monoscope) Metrics API
  slug: apitoolkit-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitoolkit/openapi/apitoolkit-metrics-api-openapi.yml
- filename: apitoolkit-monitors-api-openapi.yml
  format: yaml
  label: APIToolkit (Monoscope) Monitors API
  slug: apitoolkit-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitoolkit/openapi/apitoolkit-monitors-api-openapi.yml
- filename: apitoolkit-schema-api-openapi.yml
  format: yaml
  label: APIToolkit (Monoscope) Schema API
  slug: apitoolkit-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitoolkit/openapi/apitoolkit-schema-api-openapi.yml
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
  domain: monoscope.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 09:53:04 2027 GMT
  host: monoscope.tech
  hsts: false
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
- cert_expires: Jan 23 06:48:20 2027 GMT
  host: api.monoscope.tech
  hsts: true
  hsts_max_age: 15552000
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
name: APIToolkit (Monoscope) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIToolkit (Monoscope), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: APIToolkit (Monoscope)
provider_slug: apitoolkit
slug: apitoolkit-domain-security
source_filename: apitoolkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monoscope.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:53:04 2027 GMT\n  hsts: false\n- host: api.monoscope.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: monoscope.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apitoolkit/security/apitoolkit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Observability
- API Analytics
- API Catalog
- API Management
- API Monitoring
- API Testing
- Breaking Changes
- CLI
- Debugging
- Developer Tools
- Error Tracking
- LLM Observability
- Logs and Traces
- MCP Server
- Metrics
- Monitors
- Observability
- OpenTelemetry
- Platform
- Session Replay
---
