---
api_specs:
- filename: rentcast-avm-api-openapi.yml
  format: yaml
  label: RentCast Avm API
  slug: rentcast-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-avm-api-openapi.yml
- filename: rentcast-listings-api-openapi.yml
  format: yaml
  label: RentCast Listings API
  slug: rentcast-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-listings-api-openapi.yml
- filename: rentcast-markets-api-openapi.yml
  format: yaml
  label: RentCast Markets API
  slug: rentcast-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-markets-api-openapi.yml
- filename: rentcast-properties-api-openapi.yml
  format: yaml
  label: RentCast Properties API
  slug: rentcast-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-properties-api-openapi.yml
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
  domain: rentcast.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
  - stripe
hosts:
- cert_expires: Mar  7 01:42:31 2027 GMT
  host: www.rentcast.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 03:28:06 2027 GMT
  host: developers.rentcast.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 00:46:57 2027 GMT
  host: app.rentcast.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RentCast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RentCast, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RentCast
provider_slug: rentcast
slug: rentcast-domain-security
source_filename: rentcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rentcast.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:42:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.rentcast.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:28:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.rentcast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:46:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: rentcast.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n\
  \  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentcast/security/rentcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Data
- Valuation
- Rental Market
- AVM
---
