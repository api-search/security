---
api_specs:
- filename: highlight-io-logs-api-openapi.yml
  format: yaml
  label: Highlight (highlight.io) Logs API
  slug: highlight-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlight-io/openapi/highlight-io-logs-api-openapi.yml
- filename: highlight-io-metrics-api-openapi.yml
  format: yaml
  label: Highlight (highlight.io) Metrics API
  slug: highlight-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlight-io/openapi/highlight-io-metrics-api-openapi.yml
- filename: highlight-io-sessions-api-openapi.yml
  format: yaml
  label: Highlight (highlight.io) Sessions API
  slug: highlight-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlight-io/openapi/highlight-io-sessions-api-openapi.yml
- filename: highlight-io-traces-api-openapi.yml
  format: yaml
  label: Highlight (highlight.io) Traces API
  slug: highlight-io-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlight-io/openapi/highlight-io-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: highlight.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 23:02:47 2027 GMT
  host: highlight.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 10:31:32 2027 GMT
  host: www.highlight.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: app.highlight.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Highlight (highlight.io) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Highlight (highlight.io), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Highlight (highlight.io)
provider_slug: highlight-io
slug: highlight-io-domain-security
source_filename: highlight-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: highlight.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.highlight.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:31:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.highlight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: highlight.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/highlight-io/security/highlight-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Observability
- Session Replay
- Error Monitoring
- APM
- Logging
- Tracing
- OpenTelemetry
- Open Source
- Frontend Monitoring
- Full Stack Monitoring
---
