---
api_specs:
- filename: exterminator-fyi-academy-api-openapi.yml
  format: yaml
  label: Exterminator Academy API
  slug: exterminator-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-academy-api-openapi.yml
- filename: exterminator-fyi-admin-api-openapi.yml
  format: yaml
  label: Exterminator Admin API
  slug: exterminator-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-admin-api-openapi.yml
- filename: exterminator-fyi-categories-api-openapi.yml
  format: yaml
  label: Exterminator Categories API
  slug: exterminator-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-categories-api-openapi.yml
- filename: exterminator-fyi-certificates-api-openapi.yml
  format: yaml
  label: Exterminator Certificates API
  slug: exterminator-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-certificates-api-openapi.yml
- filename: exterminator-fyi-listings-api-openapi.yml
  format: yaml
  label: Exterminator Listings API
  slug: exterminator-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-listings-api-openapi.yml
- filename: exterminator-fyi-places-api-openapi.yml
  format: yaml
  label: Exterminator Places API
  slug: exterminator-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-places-api-openapi.yml
- filename: exterminator-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Exterminator Product Categories API
  slug: exterminator-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-product-categories-api-openapi.yml
- filename: exterminator-fyi-products-api-openapi.yml
  format: yaml
  label: Exterminator Products API
  slug: exterminator-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-products-api-openapi.yml
- filename: exterminator-fyi-sources-api-openapi.yml
  format: yaml
  label: Exterminator Sources API
  slug: exterminator-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-sources-api-openapi.yml
- filename: exterminator-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Exterminator Sponsor API
  slug: exterminator-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-sponsor-api-openapi.yml
- filename: exterminator-fyi-stats-api-openapi.yml
  format: yaml
  label: Exterminator Stats API
  slug: exterminator-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exterminator-fyi/openapi/exterminator-fyi-stats-api-openapi.yml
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
  domain: exterminator.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 01:00:56 2027 GMT
  host: exterminator.fyi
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
name: Exterminator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exterminator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Exterminator
provider_slug: exterminator-fyi
slug: exterminator-fyi-domain-security
source_filename: exterminator-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exterminator.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:00:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: exterminator.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exterminator-fyi/security/exterminator-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pest Control
- Marketplace
- North America
---
