---
api_specs:
- filename: greasecleaning-fyi-academy-api-openapi.yml
  format: yaml
  label: Grease Cleaning Academy API
  slug: greasecleaning-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-academy-api-openapi.yml
- filename: greasecleaning-fyi-admin-api-openapi.yml
  format: yaml
  label: Grease Cleaning Admin API
  slug: greasecleaning-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-admin-api-openapi.yml
- filename: greasecleaning-fyi-categories-api-openapi.yml
  format: yaml
  label: Grease Cleaning Categories API
  slug: greasecleaning-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-categories-api-openapi.yml
- filename: greasecleaning-fyi-certificates-api-openapi.yml
  format: yaml
  label: Grease Cleaning Certificates API
  slug: greasecleaning-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-certificates-api-openapi.yml
- filename: greasecleaning-fyi-listings-api-openapi.yml
  format: yaml
  label: Grease Cleaning Listings API
  slug: greasecleaning-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-listings-api-openapi.yml
- filename: greasecleaning-fyi-places-api-openapi.yml
  format: yaml
  label: Grease Cleaning Places API
  slug: greasecleaning-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-places-api-openapi.yml
- filename: greasecleaning-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Grease Cleaning Product Categories API
  slug: greasecleaning-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-product-categories-api-openapi.yml
- filename: greasecleaning-fyi-products-api-openapi.yml
  format: yaml
  label: Grease Cleaning Products API
  slug: greasecleaning-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-products-api-openapi.yml
- filename: greasecleaning-fyi-sources-api-openapi.yml
  format: yaml
  label: Grease Cleaning Sources API
  slug: greasecleaning-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-sources-api-openapi.yml
- filename: greasecleaning-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Grease Cleaning Sponsor API
  slug: greasecleaning-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-sponsor-api-openapi.yml
- filename: greasecleaning-fyi-stats-api-openapi.yml
  format: yaml
  label: Grease Cleaning Stats API
  slug: greasecleaning-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greasecleaning-fyi/openapi/greasecleaning-fyi-stats-api-openapi.yml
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
  domain: greasecleaning.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 16:52:06 2027 GMT
  host: greasecleaning.fyi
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
name: Grease Cleaning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grease Cleaning, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Grease Cleaning
provider_slug: greasecleaning-fyi
slug: greasecleaning-fyi-domain-security
source_filename: greasecleaning-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greasecleaning.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:52:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: greasecleaning.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greasecleaning-fyi/security/greasecleaning-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Cleaning
- Services
- United States
---
