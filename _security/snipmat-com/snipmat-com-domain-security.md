---
api_specs:
- filename: snipmat-com-account-api-openapi.yml
  format: yaml
  label: snipmat Account API
  slug: snipmat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipmat-com/openapi/snipmat-com-account-api-openapi.yml
- filename: snipmat-com-removebg-api-openapi.yml
  format: yaml
  label: snipmat Removebg API
  slug: snipmat-com-removebg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipmat-com/openapi/snipmat-com-removebg-api-openapi.yml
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
  domain: snipmat.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:17:47 2027 GMT
  host: snipmat.com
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
name: snipmat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for snipmat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: snipmat
provider_slug: snipmat-com
slug: snipmat-com-domain-security
source_filename: snipmat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snipmat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:17:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snipmat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snipmat-com/security/snipmat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Background Removal
- Image Processing
---
