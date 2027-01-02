---
api_specs:
- filename: loopcv-pro-openapi-generated.yml
  format: yaml
  label: LoopCV API
  slug: loopcv-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopcv-pro/openapi/_ae-authored/loopcv-pro-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopcv.pro
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 15 00:35:38 2027 GMT
  host: www.loopcv.pro
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LoopCV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoopCV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LoopCV
provider_slug: loopcv-pro
slug: loopcv-pro-domain-security
source_filename: loopcv-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.loopcv.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:35:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: loopcv.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopcv-pro/security/loopcv-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Job Board API
- Resume Parsing
- Job Search
- ATS Integration
- Recruiting
- Career Platform
- AI Recruiting
---
