---
api_specs:
- filename: carhandshake-com-openapi-generated.yml
  format: yaml
  label: Car Handshake API
  slug: carhandshake-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carhandshake-com/openapi/_ae-authored/carhandshake-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: carhandshake.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 30 05:02:26 2027 GMT
  host: carhandshake.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 08:33:14 2027 GMT
  host: api.carhandshake.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Car Handshake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Car Handshake, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Car Handshake
provider_slug: carhandshake-com
slug: carhandshake-com-domain-security
source_filename: carhandshake-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carhandshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 05:02:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.carhandshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 08:33:14 2027 GMT\n  hsts: null\ndomains:\n- domain: carhandshake.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carhandshake-com/security/carhandshake-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Car
- Marketplace
- Automotive
---
