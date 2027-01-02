---
api_specs:
- filename: openapi.json
  format: json
  label: Project Gumball
  slug: project-gumball
  spec_type: OpenAPI
  url: https://gumballtools.com/.well-known/openapi.json
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gumballtools.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 00:10:00 2027 GMT
  host: gumballtools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 00:10:00 2027 GMT
  host: amortize.gumballtools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 00:10:00 2027 GMT
  host: body-metrics.gumballtools.com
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
name: gumballtools-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gumballtools-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: gumballtools-com
provider_slug: gumballtools-com
slug: gumballtools-com-domain-security
source_filename: gumballtools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gumballtools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: amortize.gumballtools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: body-metrics.gumballtools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gumballtools.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gumballtools-com/security/gumballtools-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- MCP
- Tools
- Open Source
---
