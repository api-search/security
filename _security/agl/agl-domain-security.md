---
api_specs:
- filename: agl-agltosupplier-api-openapi.yml
  format: yaml
  label: AGL AGL To Supplier API
  slug: agl-agltosupplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-agltosupplier-api-openapi.yml
- filename: agl-codes-api-openapi.yml
  format: yaml
  label: AGL Codes API
  slug: agl-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-codes-api-openapi.yml
- filename: agl-golf-clubs-api-openapi.yml
  format: yaml
  label: AGL Golf Clubs API
  slug: agl-golf-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-golf-clubs-api-openapi.yml
- filename: agl-reservation-api-openapi.yml
  format: yaml
  label: AGL Reservation API
  slug: agl-reservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-reservation-api-openapi.yml
- filename: agl-reservations-api-openapi.yml
  format: yaml
  label: AGL Reservations API
  slug: agl-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-reservations-api-openapi.yml
- filename: agl-static-packages-api-openapi.yml
  format: yaml
  label: AGL Static Packages API
  slug: agl-static-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-static-packages-api-openapi.yml
- filename: agl-suppliertoagl-api-openapi.yml
  format: yaml
  label: AGL Supplier To AGL API
  slug: agl-suppliertoagl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-suppliertoagl-api-openapi.yml
- filename: agl-tee-times-api-openapi.yml
  format: yaml
  label: AGL Tee Times API
  slug: agl-tee-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agl/openapi/agl-tee-times-api-openapi.yml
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
  domain: aglgw.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tigergds.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: www.aglgw.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 11:16:21 2027 GMT
  host: api-doc.tigergds.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 10 00:14:16 2027 GMT
  host: gw-ota.tigergds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AGL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AGL, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AGL
provider_slug: agl
slug: agl-domain-security
source_filename: agl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aglgw.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\n- host: api-doc.tigergds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 11:16:21 2027 GMT\n  hsts: false\n- host: gw-ota.tigergds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 00:14:16 2027 GMT\n  hsts: null\ndomains:\n- domain: aglgw.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: tigergds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agl/security/agl-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Golf
- Travel
- Booking
- Reservations
- Distribution
- Tee Times
- GDS
- Hospitality
- Sports
- Leisure
- South Korea
---
