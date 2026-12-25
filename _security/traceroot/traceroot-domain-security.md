---
api_specs:
- filename: traceroot-account-api-openapi.yml
  format: yaml
  label: TraceRoot Account API
  slug: traceroot-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-account-api-openapi.yml
- filename: traceroot-alerts-api-openapi.yml
  format: yaml
  label: TraceRoot Alerts API
  slug: traceroot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-alerts-api-openapi.yml
- filename: traceroot-dashboards-api-openapi.yml
  format: yaml
  label: TraceRoot Dashboards API
  slug: traceroot-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-dashboards-api-openapi.yml
- filename: traceroot-detectors-api-openapi.yml
  format: yaml
  label: TraceRoot Detectors API
  slug: traceroot-detectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-detectors-api-openapi.yml
- filename: traceroot-labels-api-openapi.yml
  format: yaml
  label: TraceRoot Labels API
  slug: traceroot-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-labels-api-openapi.yml
- filename: traceroot-loops-api-openapi.yml
  format: yaml
  label: TraceRoot Loops API
  slug: traceroot-loops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-loops-api-openapi.yml
- filename: traceroot-offline-eval-api-openapi.yml
  format: yaml
  label: TraceRoot Offline Eval API
  slug: traceroot-offline-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-offline-eval-api-openapi.yml
- filename: traceroot-sessions-api-openapi.yml
  format: yaml
  label: TraceRoot Sessions API
  slug: traceroot-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sessions-api-openapi.yml
- filename: traceroot-signals-api-openapi.yml
  format: yaml
  label: TraceRoot Signals API
  slug: traceroot-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-signals-api-openapi.yml
- filename: traceroot-sql-api-openapi.yml
  format: yaml
  label: TraceRoot SQL API
  slug: traceroot-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sql-api-openapi.yml
- filename: traceroot-traces-api-openapi.yml
  format: yaml
  label: TraceRoot Traces API
  slug: traceroot-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-traces-api-openapi.yml
- filename: traceroot-whoami-api-openapi.yml
  format: yaml
  label: TraceRoot Whoami API
  slug: traceroot-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-whoami-api-openapi.yml
- filename: traceroot-widgets-api-openapi.yml
  format: yaml
  label: TraceRoot Widgets API
  slug: traceroot-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-widgets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: traceroot.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 13:13:58 2027 GMT
  host: traceroot.ai
  hsts: true
  hsts_max_age: 63072000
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
name: TraceRoot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TraceRoot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TraceRoot
provider_slug: traceroot
slug: traceroot-domain-security
source_filename: traceroot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traceroot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:13:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: traceroot.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traceroot/security/traceroot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Observability
- Tracing
- LLM Evaluation
- Root Cause Analysis
- Open Source
- Developer Tools
---
