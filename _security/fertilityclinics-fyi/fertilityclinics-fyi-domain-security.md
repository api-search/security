---
api_specs:
- filename: fertilityclinics-fyi-academy-api-openapi.yml
  format: yaml
  label: FertilityClinics Academy API
  slug: fertilityclinics-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-academy-api-openapi.yml
- filename: fertilityclinics-fyi-admin-api-openapi.yml
  format: yaml
  label: FertilityClinics Admin API
  slug: fertilityclinics-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-admin-api-openapi.yml
- filename: fertilityclinics-fyi-categories-api-openapi.yml
  format: yaml
  label: FertilityClinics Categories API
  slug: fertilityclinics-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-categories-api-openapi.yml
- filename: fertilityclinics-fyi-certificates-api-openapi.yml
  format: yaml
  label: FertilityClinics Certificates API
  slug: fertilityclinics-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-certificates-api-openapi.yml
- filename: fertilityclinics-fyi-listings-api-openapi.yml
  format: yaml
  label: FertilityClinics Listings API
  slug: fertilityclinics-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-listings-api-openapi.yml
- filename: fertilityclinics-fyi-places-api-openapi.yml
  format: yaml
  label: FertilityClinics Places API
  slug: fertilityclinics-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-places-api-openapi.yml
- filename: fertilityclinics-fyi-product-categories-api-openapi.yml
  format: yaml
  label: FertilityClinics Product Categories API
  slug: fertilityclinics-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-product-categories-api-openapi.yml
- filename: fertilityclinics-fyi-products-api-openapi.yml
  format: yaml
  label: FertilityClinics Products API
  slug: fertilityclinics-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-products-api-openapi.yml
- filename: fertilityclinics-fyi-sources-api-openapi.yml
  format: yaml
  label: FertilityClinics Sources API
  slug: fertilityclinics-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-sources-api-openapi.yml
- filename: fertilityclinics-fyi-sponsor-api-openapi.yml
  format: yaml
  label: FertilityClinics Sponsor API
  slug: fertilityclinics-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-sponsor-api-openapi.yml
- filename: fertilityclinics-fyi-stats-api-openapi.yml
  format: yaml
  label: FertilityClinics Stats API
  slug: fertilityclinics-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fertilityclinics-fyi/openapi/fertilityclinics-fyi-stats-api-openapi.yml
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
  domain: fertilityclinics.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:51:06 2027 GMT
  host: fertilityclinics.fyi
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
name: FertilityClinics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FertilityClinics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FertilityClinics
provider_slug: fertilityclinics-fyi
slug: fertilityclinics-fyi-domain-security
source_filename: fertilityclinics-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fertilityclinics.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:51:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fertilityclinics.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fertilityclinics-fyi/security/fertilityclinics-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- Fertility Clinics
- IVF
- Patient Tools
- CDC Data
---
