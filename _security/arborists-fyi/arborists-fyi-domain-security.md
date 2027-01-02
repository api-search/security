---
api_specs:
- filename: arborists-fyi-academy-api-openapi.yml
  format: yaml
  label: Arborists Academy API
  slug: arborists-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-academy-api-openapi.yml
- filename: arborists-fyi-admin-api-openapi.yml
  format: yaml
  label: Arborists Admin API
  slug: arborists-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-admin-api-openapi.yml
- filename: arborists-fyi-categories-api-openapi.yml
  format: yaml
  label: Arborists Categories API
  slug: arborists-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-categories-api-openapi.yml
- filename: arborists-fyi-certificates-api-openapi.yml
  format: yaml
  label: Arborists Certificates API
  slug: arborists-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-certificates-api-openapi.yml
- filename: arborists-fyi-listings-api-openapi.yml
  format: yaml
  label: Arborists Listings API
  slug: arborists-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-listings-api-openapi.yml
- filename: arborists-fyi-places-api-openapi.yml
  format: yaml
  label: Arborists Places API
  slug: arborists-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-places-api-openapi.yml
- filename: arborists-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Arborists Product Categories API
  slug: arborists-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-product-categories-api-openapi.yml
- filename: arborists-fyi-products-api-openapi.yml
  format: yaml
  label: Arborists Products API
  slug: arborists-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-products-api-openapi.yml
- filename: arborists-fyi-sources-api-openapi.yml
  format: yaml
  label: Arborists Sources API
  slug: arborists-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-sources-api-openapi.yml
- filename: arborists-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Arborists Sponsor API
  slug: arborists-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-sponsor-api-openapi.yml
- filename: arborists-fyi-stats-api-openapi.yml
  format: yaml
  label: Arborists Stats API
  slug: arborists-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arborists-fyi/openapi/arborists-fyi-stats-api-openapi.yml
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
  domain: arborists.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 02:52:45 2027 GMT
  host: arborists.fyi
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
name: Arborists Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arborists, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arborists
provider_slug: arborists-fyi
slug: arborists-fyi-domain-security
source_filename: arborists-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arborists.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:52:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: arborists.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arborists-fyi/security/arborists-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- Tree Care
- Arborist Listings
- Tree Services
- Guides
---
