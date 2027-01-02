---
api_specs:
- filename: hotelgex-es-openapi-generated.yml
  format: yaml
  label: HotelGEX REST API v1
  slug: hotelgex-rest-api-v1
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelgex-es/openapi/_ae-authored/hotelgex-es-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hotelgex.es
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 22:42:08 2027 GMT
  host: hotelgex.es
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
- cert_expires: Feb 21 14:34:36 2027 GMT
  host: app.hotelgex.es
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HotelGEX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HotelGEX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HotelGEX
provider_slug: hotelgex-es
slug: hotelgex-es-domain-security
source_filename: hotelgex-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hotelgex.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 22:42:08 2027 GMT\n  hsts: false\n- host: app.hotelgex.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:34:36 2027 GMT\n  hsts: false\ndomains:\n- domain: hotelgex.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hotelgex-es/security/hotelgex-es-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hotels
- Hospitality
- Booking Engine
- Property Management
- Channel Manager
- A2A
- MCP
- Travel
---
