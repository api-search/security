---
api_specs:
- filename: petcremation-fyi-academy-api-openapi.yml
  format: yaml
  label: PetCremation Academy API
  slug: petcremation-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-academy-api-openapi.yml
- filename: petcremation-fyi-admin-api-openapi.yml
  format: yaml
  label: PetCremation Admin API
  slug: petcremation-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-admin-api-openapi.yml
- filename: petcremation-fyi-categories-api-openapi.yml
  format: yaml
  label: PetCremation Categories API
  slug: petcremation-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-categories-api-openapi.yml
- filename: petcremation-fyi-certificates-api-openapi.yml
  format: yaml
  label: PetCremation Certificates API
  slug: petcremation-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-certificates-api-openapi.yml
- filename: petcremation-fyi-listings-api-openapi.yml
  format: yaml
  label: PetCremation Listings API
  slug: petcremation-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-listings-api-openapi.yml
- filename: petcremation-fyi-places-api-openapi.yml
  format: yaml
  label: PetCremation Places API
  slug: petcremation-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-places-api-openapi.yml
- filename: petcremation-fyi-product-categories-api-openapi.yml
  format: yaml
  label: PetCremation Product Categories API
  slug: petcremation-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-product-categories-api-openapi.yml
- filename: petcremation-fyi-products-api-openapi.yml
  format: yaml
  label: PetCremation Products API
  slug: petcremation-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-products-api-openapi.yml
- filename: petcremation-fyi-sources-api-openapi.yml
  format: yaml
  label: PetCremation Sources API
  slug: petcremation-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-sources-api-openapi.yml
- filename: petcremation-fyi-sponsor-api-openapi.yml
  format: yaml
  label: PetCremation Sponsor API
  slug: petcremation-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-sponsor-api-openapi.yml
- filename: petcremation-fyi-stats-api-openapi.yml
  format: yaml
  label: PetCremation Stats API
  slug: petcremation-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petcremation-fyi/openapi/petcremation-fyi-stats-api-openapi.yml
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
  domain: petcremation.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:49:33 2027 GMT
  host: petcremation.fyi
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
name: PetCremation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PetCremation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PetCremation
provider_slug: petcremation-fyi
slug: petcremation-fyi-domain-security
source_filename: petcremation-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: petcremation.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:49:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: petcremation.fyi\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petcremation-fyi/security/petcremation-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Directory
- Pet Care
- Aftercare
- Listings
---
