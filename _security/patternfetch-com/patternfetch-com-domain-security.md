---
api_specs:
- filename: patternfetch-com-api-openapi.json
  format: json
  label: patternfetch Api API
  slug: patternfetch-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patternfetch-com/openapi/_original/patternfetch-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: patternfetch.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 05:35:26 2027 GMT
  host: patternfetch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: patternfetch-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for patternfetch-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: patternfetch-com
provider_slug: patternfetch-com
slug: patternfetch-com-domain-security
source_filename: patternfetch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patternfetch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:35:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: patternfetch.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patternfetch-com/security/patternfetch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Fintech
- Market Data
- Stocks
- Cryptocurrency
---
