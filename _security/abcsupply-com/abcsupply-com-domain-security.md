---
api_specs:
- filename: abcsupply-com-openapi-generated.yml
  format: yaml
  label: ABC Supply Partner API
  slug: abcsupply-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abcsupply-com/openapi/_ae-authored/abcsupply-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abcsupply.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - globalsign
  - google
  - miro
  - postman
hosts:
- cert_expires: Mar  9 00:47:41 2027 GMT
  host: abcsupply.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ABC Supply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABC Supply, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ABC Supply
provider_slug: abcsupply-com
slug: abcsupply-com-domain-security
source_filename: abcsupply-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abcsupply.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:47:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: abcsupply.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - atlassian\n  - globalsign\n  - google\n  - miro\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abcsupply-com/security/abcsupply-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Roofing
- Siding
- Building Materials
- Renewable Energy
- Distribution
- Ordering
- Pricing
- Product Catalog
- Webhooks
- Invoices
- B2B
---
