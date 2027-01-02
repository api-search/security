---
api_specs:
- filename: traceloop-auto-monitor-setups-api-openapi.yml
  format: yaml
  label: Traceloop Auto Monitor Setups API
  slug: traceloop-auto-monitor-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceloop/openapi/traceloop-auto-monitor-setups-api-openapi.yml
- filename: traceloop-evaluators-api-openapi.yml
  format: yaml
  label: Traceloop Evaluators API
  slug: traceloop-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceloop/openapi/traceloop-evaluators-api-openapi.yml
- filename: traceloop-metrics-api-openapi.yml
  format: yaml
  label: Traceloop Metrics API
  slug: traceloop-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceloop/openapi/traceloop-metrics-api-openapi.yml
- filename: traceloop-organizations-api-openapi.yml
  format: yaml
  label: Traceloop Organizations API
  slug: traceloop-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceloop/openapi/traceloop-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: traceloop.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 07:01:58 2027 GMT
  host: www.traceloop.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 13:32:47 2027 GMT
  host: api.traceloop.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Traceloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traceloop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Traceloop
provider_slug: traceloop
slug: traceloop-domain-security
source_filename: traceloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.traceloop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:01:58 2027 GMT\n  hsts: null\n- host: api.traceloop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:32:47 2027 GMT\n  hsts: null\ndomains:\n- domain: traceloop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traceloop/security/traceloop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- LLM Observability
- OpenTelemetry
- AI Monitoring
- Tracing
- Evaluation
- LLM Gateway
- Prompt Management
- Machine Learning
---
