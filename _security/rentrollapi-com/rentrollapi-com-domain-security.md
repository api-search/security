---
api_specs:
- filename: rentrollapi-com-account-api-openapi.yml
  format: yaml
  label: RentRollAPI Account API
  slug: rentrollapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentrollapi-com/openapi/rentrollapi-com-account-api-openapi.yml
- filename: rentrollapi-com-extraction-api-openapi.yml
  format: yaml
  label: RentRollAPI Extraction API
  slug: rentrollapi-com-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentrollapi-com/openapi/rentrollapi-com-extraction-api-openapi.yml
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
  domain: rentrollapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 18:21:33 2027 GMT
  host: rentrollapi.com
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
name: RentRollAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RentRollAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: RentRollAPI
provider_slug: rentrollapi-com
slug: rentrollapi-com-domain-security
source_filename: rentrollapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentrollapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:21:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rentrollapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentrollapi-com/security/rentrollapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Fintech
- Real Estate
- Data Extraction
- Automation
---
