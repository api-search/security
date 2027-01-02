---
api_specs:
- filename: keyflight-io-pnr-api-openapi.yml
  format: yaml
  label: KeyFlight PNR Converter PNR API
  slug: keyflight-io-pnr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflight-io/openapi/keyflight-io-pnr-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: keyflight.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 20:57:41 2027 GMT
  host: keyflight.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KeyFlight PNR Converter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeyFlight PNR Converter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: KeyFlight PNR Converter
provider_slug: keyflight-io
slug: keyflight-io-domain-security
source_filename: keyflight-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keyflight.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:57:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: keyflight.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keyflight-io/security/keyflight-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Flights
- Visa
- PNR
- Dummy Ticket
- Travel
---
