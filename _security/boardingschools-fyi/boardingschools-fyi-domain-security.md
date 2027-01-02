---
api_specs:
- filename: boardingschools-fyi-academy-api-openapi.yml
  format: yaml
  label: Boarding Schools Academy API
  slug: boardingschools-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-academy-api-openapi.yml
- filename: boardingschools-fyi-admin-api-openapi.yml
  format: yaml
  label: Boarding Schools Admin API
  slug: boardingschools-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-admin-api-openapi.yml
- filename: boardingschools-fyi-categories-api-openapi.yml
  format: yaml
  label: Boarding Schools Categories API
  slug: boardingschools-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-categories-api-openapi.yml
- filename: boardingschools-fyi-certificates-api-openapi.yml
  format: yaml
  label: Boarding Schools Certificates API
  slug: boardingschools-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-certificates-api-openapi.yml
- filename: boardingschools-fyi-listings-api-openapi.yml
  format: yaml
  label: Boarding Schools Listings API
  slug: boardingschools-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-listings-api-openapi.yml
- filename: boardingschools-fyi-places-api-openapi.yml
  format: yaml
  label: Boarding Schools Places API
  slug: boardingschools-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-places-api-openapi.yml
- filename: boardingschools-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Boarding Schools Product Categories API
  slug: boardingschools-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-product-categories-api-openapi.yml
- filename: boardingschools-fyi-products-api-openapi.yml
  format: yaml
  label: Boarding Schools Products API
  slug: boardingschools-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-products-api-openapi.yml
- filename: boardingschools-fyi-sources-api-openapi.yml
  format: yaml
  label: Boarding Schools Sources API
  slug: boardingschools-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-sources-api-openapi.yml
- filename: boardingschools-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Boarding Schools Sponsor API
  slug: boardingschools-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-sponsor-api-openapi.yml
- filename: boardingschools-fyi-stats-api-openapi.yml
  format: yaml
  label: Boarding Schools Stats API
  slug: boardingschools-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardingschools-fyi/openapi/boardingschools-fyi-stats-api-openapi.yml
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
  domain: boardingschools.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 02:30:10 2027 GMT
  host: boardingschools.fyi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boarding Schools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boarding Schools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Boarding Schools
provider_slug: boardingschools-fyi
slug: boardingschools-fyi-domain-security
source_filename: boardingschools-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boardingschools.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:30:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: boardingschools.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boardingschools-fyi/security/boardingschools-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- Directory
- Schools
- Data
- Search
---
