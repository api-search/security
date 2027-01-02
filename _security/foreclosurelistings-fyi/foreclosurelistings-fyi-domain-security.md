---
api_specs:
- filename: foreclosurelistings-fyi-academy-api-openapi.yml
  format: yaml
  label: ForeclosureListings Academy API
  slug: foreclosurelistings-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-academy-api-openapi.yml
- filename: foreclosurelistings-fyi-admin-api-openapi.yml
  format: yaml
  label: ForeclosureListings Admin API
  slug: foreclosurelistings-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-admin-api-openapi.yml
- filename: foreclosurelistings-fyi-categories-api-openapi.yml
  format: yaml
  label: ForeclosureListings Categories API
  slug: foreclosurelistings-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-categories-api-openapi.yml
- filename: foreclosurelistings-fyi-certificates-api-openapi.yml
  format: yaml
  label: ForeclosureListings Certificates API
  slug: foreclosurelistings-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-certificates-api-openapi.yml
- filename: foreclosurelistings-fyi-listings-api-openapi.yml
  format: yaml
  label: ForeclosureListings Listings API
  slug: foreclosurelistings-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-listings-api-openapi.yml
- filename: foreclosurelistings-fyi-places-api-openapi.yml
  format: yaml
  label: ForeclosureListings Places API
  slug: foreclosurelistings-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-places-api-openapi.yml
- filename: foreclosurelistings-fyi-product-categories-api-openapi.yml
  format: yaml
  label: ForeclosureListings Product Categories API
  slug: foreclosurelistings-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-product-categories-api-openapi.yml
- filename: foreclosurelistings-fyi-products-api-openapi.yml
  format: yaml
  label: ForeclosureListings Products API
  slug: foreclosurelistings-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-products-api-openapi.yml
- filename: foreclosurelistings-fyi-sources-api-openapi.yml
  format: yaml
  label: ForeclosureListings Sources API
  slug: foreclosurelistings-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-sources-api-openapi.yml
- filename: foreclosurelistings-fyi-sponsor-api-openapi.yml
  format: yaml
  label: ForeclosureListings Sponsor API
  slug: foreclosurelistings-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-sponsor-api-openapi.yml
- filename: foreclosurelistings-fyi-stats-api-openapi.yml
  format: yaml
  label: ForeclosureListings Stats API
  slug: foreclosurelistings-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreclosurelistings-fyi/openapi/foreclosurelistings-fyi-stats-api-openapi.yml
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
  domain: foreclosurelistings.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:49:34 2027 GMT
  host: foreclosurelistings.fyi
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
name: ForeclosureListings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ForeclosureListings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ForeclosureListings
provider_slug: foreclosurelistings-fyi
slug: foreclosurelistings-fyi-domain-security
source_filename: foreclosurelistings-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foreclosurelistings.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:49:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: foreclosurelistings.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foreclosurelistings-fyi/security/foreclosurelistings-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Foreclosure
- Housing Counseling
- Legal Aid
- Public Records
- Directory
- Real Estate
---
