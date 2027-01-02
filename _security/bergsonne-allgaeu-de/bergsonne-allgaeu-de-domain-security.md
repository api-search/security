---
api_specs:
- filename: bergsonne-allgaeu-de-availability-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Availability API
  slug: bergsonne-allgaeu-de-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-availability-api-openapi.yml
- filename: bergsonne-allgaeu-de-bookings-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Bookings API
  slug: bergsonne-allgaeu-de-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-bookings-api-openapi.yml
- filename: bergsonne-allgaeu-de-fact-sheet-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Fact Sheet API
  slug: bergsonne-allgaeu-de-fact-sheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-fact-sheet-api-openapi.yml
- filename: bergsonne-allgaeu-de-hotel-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Hotel API
  slug: bergsonne-allgaeu-de-hotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-hotel-api-openapi.yml
- filename: bergsonne-allgaeu-de-hotel-bergsonne-allg-u-booking-api-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Hotel Bergsonne Allgäu Booking API
  slug: bergsonne-allgaeu-de-hotel-bergsonne-allg-u-booking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-hotel-bergsonne-allg-u-booking-api-api-openapi.yml
- filename: bergsonne-allgaeu-de-price-quote-api-openapi.yml
  format: yaml
  label: Hotel Bergsonne Allgäu Price Quote API
  slug: bergsonne-allgaeu-de-price-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bergsonne-allgaeu-de/openapi/bergsonne-allgaeu-de-price-quote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - https
      target: bergsonne-allgaeu.de
    published: true
  dnssec: true
  dnssec_validated: true
  domain: bergsonne-allgaeu.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 06:04:30 2027 GMT
  host: bergsonne-allgaeu.de
  hsts: true
  hsts_max_age: 31536000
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
name: Hotel Bergsonne Allgäu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hotel Bergsonne Allgäu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hotel Bergsonne Allgäu
provider_slug: bergsonne-allgaeu-de
slug: bergsonne-allgaeu-de-domain-security
source_filename: bergsonne-allgaeu-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bergsonne-allgaeu.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:04:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bergsonne-allgaeu.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: bergsonne-allgaeu.de\n      alpn:\n      - https\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/bergsonne-allgaeu-de/security/bergsonne-allgaeu-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hotels
- Hospitality
- Travel
- Germany
- Allgäu
- Retreat
---
