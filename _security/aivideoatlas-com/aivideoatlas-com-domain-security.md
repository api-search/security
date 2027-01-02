---
api_specs:
- filename: aivideoatlas-com-plan-shots-api-openapi.yml
  format: yaml
  label: AI Video Atlas Plan Shots API
  slug: aivideoatlas-com-plan-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideoatlas-com/openapi/aivideoatlas-com-plan-shots-api-openapi.yml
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
  domain: aivideoatlas.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 16:40:51 2027 GMT
  host: aivideoatlas.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 17:29:52 2027 GMT
  host: mcp.aivideoatlas.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AI Video Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Video Atlas, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AI Video Atlas
provider_slug: aivideoatlas-com
slug: aivideoatlas-com-domain-security
source_filename: aivideoatlas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aivideoatlas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:40:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: mcp.aivideoatlas.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:29:52 2027 GMT\n  hsts: false\ndomains:\n- domain: aivideoatlas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aivideoatlas-com/security/aivideoatlas-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Video
- Comparison
- Pricing
- Tools
---
