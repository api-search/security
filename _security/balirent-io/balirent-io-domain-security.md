---
api_specs:
- filename: balirent-io-areas-api-openapi.yml
  format: yaml
  label: BaliRent Areas API
  slug: balirent-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-areas-api-openapi.yml
- filename: balirent-io-models-api-openapi.yml
  format: yaml
  label: BaliRent Models API
  slug: balirent-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-models-api-openapi.yml
- filename: balirent-io-offers-api-openapi.yml
  format: yaml
  label: BaliRent Offers API
  slug: balirent-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-offers-api-openapi.yml
- filename: balirent-io-variants-api-openapi.yml
  format: yaml
  label: BaliRent Variants API
  slug: balirent-io-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-variants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: balirent.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 08:43:42 2027 GMT
  host: balirent.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BaliRent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BaliRent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BaliRent
provider_slug: balirent-io
slug: balirent-io-domain-security
source_filename: balirent-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: balirent.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:43:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: balirent.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/balirent-io/security/balirent-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Travel
- Vehicle Rental
- Scooter Rental
- Car Rental
- Marketplace
- Bali
- Indonesia
- MCP
- Agents
---
