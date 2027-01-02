---
api_specs:
- filename: extinguishers-fyi-academy-api-openapi.yml
  format: yaml
  label: Extinguishers Academy API
  slug: extinguishers-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-academy-api-openapi.yml
- filename: extinguishers-fyi-admin-api-openapi.yml
  format: yaml
  label: Extinguishers Admin API
  slug: extinguishers-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-admin-api-openapi.yml
- filename: extinguishers-fyi-categories-api-openapi.yml
  format: yaml
  label: Extinguishers Categories API
  slug: extinguishers-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-categories-api-openapi.yml
- filename: extinguishers-fyi-certificates-api-openapi.yml
  format: yaml
  label: Extinguishers Certificates API
  slug: extinguishers-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-certificates-api-openapi.yml
- filename: extinguishers-fyi-listings-api-openapi.yml
  format: yaml
  label: Extinguishers Listings API
  slug: extinguishers-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-listings-api-openapi.yml
- filename: extinguishers-fyi-places-api-openapi.yml
  format: yaml
  label: Extinguishers Places API
  slug: extinguishers-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-places-api-openapi.yml
- filename: extinguishers-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Extinguishers Product Categories API
  slug: extinguishers-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-product-categories-api-openapi.yml
- filename: extinguishers-fyi-products-api-openapi.yml
  format: yaml
  label: Extinguishers Products API
  slug: extinguishers-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-products-api-openapi.yml
- filename: extinguishers-fyi-sources-api-openapi.yml
  format: yaml
  label: Extinguishers Sources API
  slug: extinguishers-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-sources-api-openapi.yml
- filename: extinguishers-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Extinguishers Sponsor API
  slug: extinguishers-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-sponsor-api-openapi.yml
- filename: extinguishers-fyi-stats-api-openapi.yml
  format: yaml
  label: Extinguishers Stats API
  slug: extinguishers-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extinguishers-fyi/openapi/extinguishers-fyi-stats-api-openapi.yml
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
  domain: extinguishers.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 04:00:25 2027 GMT
  host: extinguishers.fyi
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
name: Extinguishers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extinguishers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Extinguishers
provider_slug: extinguishers-fyi
slug: extinguishers-fyi-domain-security
source_filename: extinguishers-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: extinguishers.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:00:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: extinguishers.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extinguishers-fyi/security/extinguishers-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fire Safety
- Service Marketplace
- US
- Extinguishers
---
