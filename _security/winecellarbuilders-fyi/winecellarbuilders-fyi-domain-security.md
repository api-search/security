---
api_specs:
- filename: winecellarbuilders-fyi-academy-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Academy API
  slug: winecellarbuilders-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-academy-api-openapi.yml
- filename: winecellarbuilders-fyi-admin-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Admin API
  slug: winecellarbuilders-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-admin-api-openapi.yml
- filename: winecellarbuilders-fyi-categories-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Categories API
  slug: winecellarbuilders-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-categories-api-openapi.yml
- filename: winecellarbuilders-fyi-certificates-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Certificates API
  slug: winecellarbuilders-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-certificates-api-openapi.yml
- filename: winecellarbuilders-fyi-listings-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Listings API
  slug: winecellarbuilders-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-listings-api-openapi.yml
- filename: winecellarbuilders-fyi-places-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Places API
  slug: winecellarbuilders-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-places-api-openapi.yml
- filename: winecellarbuilders-fyi-product-categories-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Product Categories API
  slug: winecellarbuilders-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-product-categories-api-openapi.yml
- filename: winecellarbuilders-fyi-products-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Products API
  slug: winecellarbuilders-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-products-api-openapi.yml
- filename: winecellarbuilders-fyi-sources-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Sources API
  slug: winecellarbuilders-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-sources-api-openapi.yml
- filename: winecellarbuilders-fyi-sponsor-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Sponsor API
  slug: winecellarbuilders-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-sponsor-api-openapi.yml
- filename: winecellarbuilders-fyi-stats-api-openapi.yml
  format: yaml
  label: WineCellarBuilders Stats API
  slug: winecellarbuilders-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winecellarbuilders-fyi/openapi/winecellarbuilders-fyi-stats-api-openapi.yml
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
  domain: winecellarbuilders.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 11:13:09 2027 GMT
  host: winecellarbuilders.fyi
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
name: WineCellarBuilders Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WineCellarBuilders, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WineCellarBuilders
provider_slug: winecellarbuilders-fyi
slug: winecellarbuilders-fyi-domain-security
source_filename: winecellarbuilders-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: winecellarbuilders.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:13:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: winecellarbuilders.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/winecellarbuilders-fyi/security/winecellarbuilders-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Wine
- Home Improvement
---
