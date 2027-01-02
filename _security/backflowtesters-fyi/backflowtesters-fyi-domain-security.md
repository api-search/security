---
api_specs:
- filename: backflowtesters-fyi-academy-api-openapi.yml
  format: yaml
  label: Backflow Testers Academy API
  slug: backflowtesters-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-academy-api-openapi.yml
- filename: backflowtesters-fyi-admin-api-openapi.yml
  format: yaml
  label: Backflow Testers Admin API
  slug: backflowtesters-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-admin-api-openapi.yml
- filename: backflowtesters-fyi-categories-api-openapi.yml
  format: yaml
  label: Backflow Testers Categories API
  slug: backflowtesters-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-categories-api-openapi.yml
- filename: backflowtesters-fyi-certificates-api-openapi.yml
  format: yaml
  label: Backflow Testers Certificates API
  slug: backflowtesters-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-certificates-api-openapi.yml
- filename: backflowtesters-fyi-listings-api-openapi.yml
  format: yaml
  label: Backflow Testers Listings API
  slug: backflowtesters-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-listings-api-openapi.yml
- filename: backflowtesters-fyi-places-api-openapi.yml
  format: yaml
  label: Backflow Testers Places API
  slug: backflowtesters-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-places-api-openapi.yml
- filename: backflowtesters-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Backflow Testers Product Categories API
  slug: backflowtesters-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-product-categories-api-openapi.yml
- filename: backflowtesters-fyi-products-api-openapi.yml
  format: yaml
  label: Backflow Testers Products API
  slug: backflowtesters-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-products-api-openapi.yml
- filename: backflowtesters-fyi-sources-api-openapi.yml
  format: yaml
  label: Backflow Testers Sources API
  slug: backflowtesters-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-sources-api-openapi.yml
- filename: backflowtesters-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Backflow Testers Sponsor API
  slug: backflowtesters-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-sponsor-api-openapi.yml
- filename: backflowtesters-fyi-stats-api-openapi.yml
  format: yaml
  label: Backflow Testers Stats API
  slug: backflowtesters-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backflowtesters-fyi/openapi/backflowtesters-fyi-stats-api-openapi.yml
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
  domain: backflowtesters.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 05:04:18 2027 GMT
  host: backflowtesters.fyi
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
name: Backflow Testers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backflow Testers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Backflow Testers
provider_slug: backflowtesters-fyi
slug: backflowtesters-fyi-domain-security
source_filename: backflowtesters-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: backflowtesters.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:04:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: backflowtesters.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backflowtesters-fyi/security/backflowtesters-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Water
- Utilities
- Data
---
