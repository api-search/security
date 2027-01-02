---
api_specs:
- filename: homechecker-com-au-api-openapi.json
  format: json
  label: Homechecker Guides Read API API
  slug: homechecker-guides-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homechecker-com-au/openapi/_original/homechecker-com-au-api-openapi.json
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
  domain: homechecker.com.au
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - postman
hosts:
- cert_expires: Feb 23 06:40:37 2027 GMT
  host: homechecker.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 05:15:58 2027 GMT
  host: mcp.homechecker.com.au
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
name: Homechecker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Homechecker, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Homechecker
provider_slug: homechecker-com-au
slug: homechecker-com-au-domain-security
source_filename: homechecker-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: homechecker.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:40:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.homechecker.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:15:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: homechecker.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/homechecker-com-au/security/homechecker-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Assessment
- Australia
- Home Inspection
- Residential
---
