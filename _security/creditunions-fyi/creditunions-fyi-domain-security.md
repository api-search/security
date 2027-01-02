---
api_specs:
- filename: creditunions-fyi-academy-api-openapi.yml
  format: yaml
  label: CreditUnions Academy API
  slug: creditunions-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-academy-api-openapi.yml
- filename: creditunions-fyi-admin-api-openapi.yml
  format: yaml
  label: CreditUnions Admin API
  slug: creditunions-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-admin-api-openapi.yml
- filename: creditunions-fyi-categories-api-openapi.yml
  format: yaml
  label: CreditUnions Categories API
  slug: creditunions-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-categories-api-openapi.yml
- filename: creditunions-fyi-certificates-api-openapi.yml
  format: yaml
  label: CreditUnions Certificates API
  slug: creditunions-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-certificates-api-openapi.yml
- filename: creditunions-fyi-listings-api-openapi.yml
  format: yaml
  label: CreditUnions Listings API
  slug: creditunions-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-listings-api-openapi.yml
- filename: creditunions-fyi-places-api-openapi.yml
  format: yaml
  label: CreditUnions Places API
  slug: creditunions-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-places-api-openapi.yml
- filename: creditunions-fyi-product-categories-api-openapi.yml
  format: yaml
  label: CreditUnions Product Categories API
  slug: creditunions-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-product-categories-api-openapi.yml
- filename: creditunions-fyi-products-api-openapi.yml
  format: yaml
  label: CreditUnions Products API
  slug: creditunions-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-products-api-openapi.yml
- filename: creditunions-fyi-sources-api-openapi.yml
  format: yaml
  label: CreditUnions Sources API
  slug: creditunions-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-sources-api-openapi.yml
- filename: creditunions-fyi-sponsor-api-openapi.yml
  format: yaml
  label: CreditUnions Sponsor API
  slug: creditunions-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-sponsor-api-openapi.yml
- filename: creditunions-fyi-stats-api-openapi.yml
  format: yaml
  label: CreditUnions Stats API
  slug: creditunions-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditunions-fyi/openapi/creditunions-fyi-stats-api-openapi.yml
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
  domain: creditunions.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:54:35 2027 GMT
  host: creditunions.fyi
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
name: CreditUnions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CreditUnions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CreditUnions
provider_slug: creditunions-fyi
slug: creditunions-fyi-domain-security
source_filename: creditunions-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: creditunions.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:54:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: creditunions.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creditunions-fyi/security/creditunions-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Credit Union
- Membership eligibility
- NCUA data
---
