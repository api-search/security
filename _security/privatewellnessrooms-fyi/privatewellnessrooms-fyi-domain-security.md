---
api_specs:
- filename: privatewellnessrooms-fyi-academy-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Academy API
  slug: privatewellnessrooms-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-academy-api-openapi.yml
- filename: privatewellnessrooms-fyi-admin-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Admin API
  slug: privatewellnessrooms-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-admin-api-openapi.yml
- filename: privatewellnessrooms-fyi-categories-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Categories API
  slug: privatewellnessrooms-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-categories-api-openapi.yml
- filename: privatewellnessrooms-fyi-certificates-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Certificates API
  slug: privatewellnessrooms-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-certificates-api-openapi.yml
- filename: privatewellnessrooms-fyi-listings-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Listings API
  slug: privatewellnessrooms-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-listings-api-openapi.yml
- filename: privatewellnessrooms-fyi-places-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Places API
  slug: privatewellnessrooms-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-places-api-openapi.yml
- filename: privatewellnessrooms-fyi-product-categories-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Product Categories API
  slug: privatewellnessrooms-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-product-categories-api-openapi.yml
- filename: privatewellnessrooms-fyi-products-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Products API
  slug: privatewellnessrooms-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-products-api-openapi.yml
- filename: privatewellnessrooms-fyi-sources-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Sources API
  slug: privatewellnessrooms-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-sources-api-openapi.yml
- filename: privatewellnessrooms-fyi-sponsor-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Sponsor API
  slug: privatewellnessrooms-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-sponsor-api-openapi.yml
- filename: privatewellnessrooms-fyi-stats-api-openapi.yml
  format: yaml
  label: PrivateWellnessRooms Stats API
  slug: privatewellnessrooms-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatewellnessrooms-fyi/openapi/privatewellnessrooms-fyi-stats-api-openapi.yml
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
  domain: privatewellnessrooms.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 11:13:06 2027 GMT
  host: privatewellnessrooms.fyi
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
name: PrivateWellnessRooms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrivateWellnessRooms, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PrivateWellnessRooms
provider_slug: privatewellnessrooms-fyi
slug: privatewellnessrooms-fyi-domain-security
source_filename: privatewellnessrooms-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: privatewellnessrooms.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:13:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: privatewellnessrooms.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/privatewellnessrooms-fyi/security/privatewellnessrooms-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wellness
- Sauna
- Steam Room
- Cold Plunge
---
