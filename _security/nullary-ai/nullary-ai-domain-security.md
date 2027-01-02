---
api_specs:
- filename: nullary-ai-openapi-generated.yml
  format: yaml
  label: Nullary API
  slug: nullary-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nullary-ai/openapi/_ae-authored/nullary-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nullary.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 13:59:22 2027 GMT
  host: nullary.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 21:47:51 2027 GMT
  host: api.nullary.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nullary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nullary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Nullary
provider_slug: nullary-ai
slug: nullary-ai-domain-security
source_filename: nullary-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nullary.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:59:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nullary.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:47:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nullary.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nullary-ai/security/nullary-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Drug Discovery
- Negative Results
- MCP Server
---
