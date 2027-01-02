---
api_specs:
- filename: drivingschools-fyi-academy-api-openapi.yml
  format: yaml
  label: Driving Schools Academy API
  slug: drivingschools-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-academy-api-openapi.yml
- filename: drivingschools-fyi-admin-api-openapi.yml
  format: yaml
  label: Driving Schools Admin API
  slug: drivingschools-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-admin-api-openapi.yml
- filename: drivingschools-fyi-categories-api-openapi.yml
  format: yaml
  label: Driving Schools Categories API
  slug: drivingschools-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-categories-api-openapi.yml
- filename: drivingschools-fyi-certificates-api-openapi.yml
  format: yaml
  label: Driving Schools Certificates API
  slug: drivingschools-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-certificates-api-openapi.yml
- filename: drivingschools-fyi-listings-api-openapi.yml
  format: yaml
  label: Driving Schools Listings API
  slug: drivingschools-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-listings-api-openapi.yml
- filename: drivingschools-fyi-places-api-openapi.yml
  format: yaml
  label: Driving Schools Places API
  slug: drivingschools-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-places-api-openapi.yml
- filename: drivingschools-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Driving Schools Product Categories API
  slug: drivingschools-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-product-categories-api-openapi.yml
- filename: drivingschools-fyi-products-api-openapi.yml
  format: yaml
  label: Driving Schools Products API
  slug: drivingschools-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-products-api-openapi.yml
- filename: drivingschools-fyi-sources-api-openapi.yml
  format: yaml
  label: Driving Schools Sources API
  slug: drivingschools-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-sources-api-openapi.yml
- filename: drivingschools-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Driving Schools Sponsor API
  slug: drivingschools-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-sponsor-api-openapi.yml
- filename: drivingschools-fyi-stats-api-openapi.yml
  format: yaml
  label: Driving Schools Stats API
  slug: drivingschools-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivingschools-fyi/openapi/drivingschools-fyi-stats-api-openapi.yml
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
  domain: drivingschools.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:51:16 2027 GMT
  host: drivingschools.fyi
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
name: Driving Schools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Driving Schools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Driving Schools
provider_slug: drivingschools-fyi
slug: drivingschools-fyi-domain-security
source_filename: drivingschools-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drivingschools.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:51:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: drivingschools.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drivingschools-fyi/security/drivingschools-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- Driving Schools
- Learner Guides
- API for Developers
---
