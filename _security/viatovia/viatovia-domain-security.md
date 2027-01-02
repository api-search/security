---
api_specs:
- filename: viatovia-booking-api-api-openapi.yml
  format: yaml
  label: ViaToVia Booking API
  slug: viatovia-booking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-booking-api-api-openapi.yml
- filename: viatovia-bookings-api-openapi.yml
  format: yaml
  label: ViaToVia Bookings API
  slug: viatovia-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-bookings-api-openapi.yml
- filename: viatovia-reference-data-api-openapi.yml
  format: yaml
  label: ViaToVia Reference data API
  slug: viatovia-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-reference-data-api-openapi.yml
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
  domain: viatovia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 23 15:42:05 2027 GMT
  host: viatovia.com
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
- cert_expires: Feb 23 15:42:05 2027 GMT
  host: api.viatovia.com
  hsts: false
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
- cert_expires: Feb 23 15:42:05 2027 GMT
  host: api-sandbox.viatovia.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ViaToVia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ViaToVia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ViaToVia
provider_slug: viatovia
slug: viatovia-domain-security
source_filename: viatovia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viatovia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.viatovia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:42:05 2027 GMT\n  hsts: false\n- host: api-sandbox.viatovia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:42:05 2027 GMT\n  hsts: false\ndomains:\n- domain: viatovia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viatovia/security/viatovia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transportation
- Marketplace
- Travel
- Booking
---
