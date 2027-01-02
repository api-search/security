---
api_specs:
- filename: luxurygaragebuilders-fyi-academy-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Academy API
  slug: luxurygaragebuilders-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-academy-api-openapi.yml
- filename: luxurygaragebuilders-fyi-admin-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Admin API
  slug: luxurygaragebuilders-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-admin-api-openapi.yml
- filename: luxurygaragebuilders-fyi-categories-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Categories API
  slug: luxurygaragebuilders-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-categories-api-openapi.yml
- filename: luxurygaragebuilders-fyi-certificates-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Certificates API
  slug: luxurygaragebuilders-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-certificates-api-openapi.yml
- filename: luxurygaragebuilders-fyi-listings-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Listings API
  slug: luxurygaragebuilders-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-listings-api-openapi.yml
- filename: luxurygaragebuilders-fyi-places-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Places API
  slug: luxurygaragebuilders-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-places-api-openapi.yml
- filename: luxurygaragebuilders-fyi-product-categories-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Product Categories API
  slug: luxurygaragebuilders-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-product-categories-api-openapi.yml
- filename: luxurygaragebuilders-fyi-products-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Products API
  slug: luxurygaragebuilders-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-products-api-openapi.yml
- filename: luxurygaragebuilders-fyi-sources-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Sources API
  slug: luxurygaragebuilders-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-sources-api-openapi.yml
- filename: luxurygaragebuilders-fyi-sponsor-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Sponsor API
  slug: luxurygaragebuilders-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-sponsor-api-openapi.yml
- filename: luxurygaragebuilders-fyi-stats-api-openapi.yml
  format: yaml
  label: LuxuryGarageBuilders Stats API
  slug: luxurygaragebuilders-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxurygaragebuilders-fyi/openapi/luxurygaragebuilders-fyi-stats-api-openapi.yml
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
  domain: luxurygaragebuilders.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 10:50:58 2027 GMT
  host: luxurygaragebuilders.fyi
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
name: LuxuryGarageBuilders Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LuxuryGarageBuilders, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LuxuryGarageBuilders
provider_slug: luxurygaragebuilders-fyi
slug: luxurygaragebuilders-fyi-domain-security
source_filename: luxurygaragebuilders-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: luxurygaragebuilders.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:50:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: luxurygaragebuilders.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luxurygaragebuilders-fyi/security/luxurygaragebuilders-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Garage
- Luxury
- Builders
- Automotive
---
