---
api_specs:
- filename: nutrigraphapi-com-products-api-openapi.yml
  format: yaml
  label: NutriGraphAPI Products API
  slug: nutrigraphapi-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrigraphapi-com/openapi/nutrigraphapi-com-products-api-openapi.yml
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
  domain: nutrigraphapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 01:21:23 2027 GMT
  host: nutrigraphapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 13:12:47 2027 GMT
  host: api.nutrigraphapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NutriGraphAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NutriGraphAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NutriGraphAPI
provider_slug: nutrigraphapi-com
slug: nutrigraphapi-com-domain-security
source_filename: nutrigraphapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nutrigraphapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 01:21:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nutrigraphapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 13:12:47 2027 GMT\n  hsts: null\ndomains:\n- domain: nutrigraphapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nutrigraphapi-com/security/nutrigraphapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food API
- Nutrition Data
- Allergen Data
- Product Labels
- Sustainability
- Quality Scores
- CPG Analytics
---
