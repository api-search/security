---
api_specs:
- filename: australian-bureau-of-statistics-get-data-api-openapi.yml
  format: yaml
  label: Australian Bureau of Statistics Get Data API
  slug: australian-bureau-of-statistics-get-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-bureau-of-statistics/openapi/australian-bureau-of-statistics-get-data-api-openapi.yml
- filename: australian-bureau-of-statistics-get-metadata-api-openapi.yml
  format: yaml
  label: Australian Bureau of Statistics Get Metadata API
  slug: australian-bureau-of-statistics-get-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-bureau-of-statistics/openapi/australian-bureau-of-statistics-get-metadata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abs.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: www.abs.gov.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: abs.gov.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: data.api.abs.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Australian Bureau of Statistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Bureau of Statistics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Australian Bureau of Statistics
provider_slug: australian-bureau-of-statistics
slug: australian-bureau-of-statistics-domain-security
source_filename: australian-bureau-of-statistics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abs.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: abs.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.api.abs.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: abs.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/australian-bureau-of-statistics/security/australian-bureau-of-statistics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Government
- Statistics
- Open Data
- SDMX
- Census
- Economic Indicators
- Australia
---
