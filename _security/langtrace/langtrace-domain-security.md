---
api_specs:
- filename: langtrace-projects-api-openapi.yml
  format: yaml
  label: Langtrace AI Projects API
  slug: langtrace-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langtrace/openapi/langtrace-projects-api-openapi.yml
- filename: langtrace-prompt-registry-api-openapi.yml
  format: yaml
  label: Langtrace AI Prompt Registry API
  slug: langtrace-prompt-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langtrace/openapi/langtrace-prompt-registry-api-openapi.yml
- filename: langtrace-traces-api-openapi.yml
  format: yaml
  label: Langtrace AI Traces API
  slug: langtrace-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langtrace/openapi/langtrace-traces-api-openapi.yml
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
  domain: langtrace.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:08:34 2027 GMT
  host: www.langtrace.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 13:36:53 2027 GMT
  host: docs.langtrace.ai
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
- cert_expires: Jan 24 14:08:26 2027 GMT
  host: app.langtrace.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Langtrace AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Langtrace AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Langtrace AI
provider_slug: langtrace
slug: langtrace-domain-security
source_filename: langtrace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.langtrace.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:08:34 2027 GMT\n  hsts: null\n- host: docs.langtrace.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:36:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.langtrace.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:08:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: langtrace.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langtrace/security/langtrace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Observability
- OpenTelemetry
- Tracing
- Open Source
---
