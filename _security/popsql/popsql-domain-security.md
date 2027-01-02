---
api_specs:
- filename: popsql-data-catalog-api-openapi.yml
  format: yaml
  label: PopSQL Data Catalog API
  slug: popsql-data-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popsql/openapi/popsql-data-catalog-api-openapi.yml
- filename: popsql-query-runs-api-openapi.yml
  format: yaml
  label: PopSQL Query Runs API
  slug: popsql-query-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popsql/openapi/popsql-query-runs-api-openapi.yml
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
  domain: popsql.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 27 20:11:04 2027 GMT
  host: popsql.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 21:59:55 2027 GMT
  host: docs.popsql.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 13 09:05:18 2027 GMT
  host: api.popsql.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PopSQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PopSQL, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PopSQL
provider_slug: popsql
slug: popsql-domain-security
source_filename: popsql-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: popsql.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 20:11:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.popsql.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:59:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.popsql.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 13 09:05:18 2027 GMT\n  hsts: null\ndomains:\n- domain: popsql.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/popsql/security/popsql-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SQL
- Collaboration
- Data Analytics
- Cloud
---
