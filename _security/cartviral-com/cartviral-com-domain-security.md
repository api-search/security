---
api_specs:
- filename: cartviral-com-account-api-openapi.yml
  format: yaml
  label: CartViral Account API
  slug: cartviral-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-account-api-openapi.yml
- filename: cartviral-com-carousels-api-openapi.yml
  format: yaml
  label: CartViral Carousels API
  slug: cartviral-com-carousels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-carousels-api-openapi.yml
- filename: cartviral-com-characters-api-openapi.yml
  format: yaml
  label: CartViral Characters API
  slug: cartviral-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-characters-api-openapi.yml
- filename: cartviral-com-clips-api-openapi.yml
  format: yaml
  label: CartViral Clips API
  slug: cartviral-com-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-clips-api-openapi.yml
- filename: cartviral-com-create-api-openapi.yml
  format: yaml
  label: CartViral Create API
  slug: cartviral-com-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-create-api-openapi.yml
- filename: cartviral-com-creations-api-openapi.yml
  format: yaml
  label: CartViral Creations API
  slug: cartviral-com-creations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-creations-api-openapi.yml
- filename: cartviral-com-media-api-openapi.yml
  format: yaml
  label: CartViral Media API
  slug: cartviral-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-media-api-openapi.yml
- filename: cartviral-com-offers-api-openapi.yml
  format: yaml
  label: CartViral Offers API
  slug: cartviral-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-offers-api-openapi.yml
- filename: cartviral-com-photos-api-openapi.yml
  format: yaml
  label: CartViral Photos API
  slug: cartviral-com-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-photos-api-openapi.yml
- filename: cartviral-com-pitches-api-openapi.yml
  format: yaml
  label: CartViral Pitches API
  slug: cartviral-com-pitches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-pitches-api-openapi.yml
- filename: cartviral-com-products-api-openapi.yml
  format: yaml
  label: CartViral Products API
  slug: cartviral-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-products-api-openapi.yml
- filename: cartviral-com-static-ads-api-openapi.yml
  format: yaml
  label: CartViral Static Ads API
  slug: cartviral-com-static-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartviral-com/openapi/cartviral-com-static-ads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cartviral.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 03:27:00 2027 GMT
  host: cartviral.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 18:57:36 2027 GMT
  host: app.cartviral.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CartViral Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CartViral, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CartViral
provider_slug: cartviral-com
slug: cartviral-com-domain-security
source_filename: cartviral-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cartviral.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.cartviral.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:57:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cartviral.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cartviral-com/security/cartviral-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Video Generation
- Marketing
---
