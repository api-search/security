---
api_specs:
- filename: trove-contributor-api-openapi.yml
  format: yaml
  label: Trove Contributor API
  slug: trove-contributor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-contributor-api-openapi.yml
- filename: trove-list-api-openapi.yml
  format: yaml
  label: Trove List API
  slug: trove-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-list-api-openapi.yml
- filename: trove-newspaper-api-openapi.yml
  format: yaml
  label: Trove Newspaper API
  slug: trove-newspaper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-newspaper-api-openapi.yml
- filename: trove-people-api-openapi.yml
  format: yaml
  label: Trove People API
  slug: trove-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-people-api-openapi.yml
- filename: trove-search-api-openapi.yml
  format: yaml
  label: Trove Search API
  slug: trove-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-search-api-openapi.yml
- filename: trove-work-api-openapi.yml
  format: yaml
  label: Trove Work API
  slug: trove-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trove/openapi/trove-work-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nla.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  9 13:04:48 2027 GMT
  host: trove.nla.gov.au
  hsts: true
  hsts_max_age: 15811200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 13:04:48 2027 GMT
  host: api.trove.nla.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Trove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trove, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trove
provider_slug: trove
slug: trove-domain-security
source_filename: trove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trove.nla.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:04:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15811200\n- host: api.trove.nla.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:04:48 2027 GMT\n  hsts: null\ndomains:\n- domain: nla.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trove/security/trove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Public APIs
- Library
- Cultural Heritage
- Digitised Newspapers
- Archives
- Open Data
- Australia
- Search
---
