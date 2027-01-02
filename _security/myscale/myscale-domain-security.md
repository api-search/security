---
api_specs:
- filename: myscale-query-api-openapi.yml
  format: yaml
  label: MyScale Query API
  slug: myscale-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myscale/openapi/myscale-query-api-openapi.yml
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
  domain: myscale.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 30 23:59:55 2027 GMT
  host: www.myscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:25:45 2027 GMT
  host: docs.myscale.com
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
name: MyScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyScale, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MyScale
provider_slug: myscale
slug: myscale-domain-security
source_filename: myscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.myscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:25:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: myscale.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myscale/security/myscale-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Vector Search
- SQL
- ClickHouse
- Full-Text Search
- RAG
---
