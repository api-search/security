---
api_specs:
- filename: open-trivia-db-categories-api-openapi.yml
  format: yaml
  label: Open Trivia DB Categories API
  slug: open-trivia-db-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-trivia-db/openapi/open-trivia-db-categories-api-openapi.yml
- filename: open-trivia-db-questions-api-openapi.yml
  format: yaml
  label: Open Trivia DB Questions API
  slug: open-trivia-db-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-trivia-db/openapi/open-trivia-db-questions-api-openapi.yml
- filename: open-trivia-db-tokens-api-openapi.yml
  format: yaml
  label: Open Trivia DB Tokens API
  slug: open-trivia-db-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-trivia-db/openapi/open-trivia-db-tokens-api-openapi.yml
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
  domain: opentdb.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 12:44:14 2027 GMT
  host: opentdb.com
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
name: Open Trivia DB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Trivia DB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Open Trivia DB
provider_slug: open-trivia-db
slug: open-trivia-db-domain-security
source_filename: open-trivia-db-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentdb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:44:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opentdb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-trivia-db/security/open-trivia-db-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Free
- Games
- Questions
- Trivia
- Quiz
- Open Data
- Public APIs
- Open Source
---
