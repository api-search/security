---
api_specs:
- filename: qrx-codes-api-openapi.yml
  format: yaml
  label: QRX Codes API
  slug: qrx-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrx/openapi/qrx-codes-api-openapi.yml
- filename: qrx-qrx-api-api-openapi.yml
  format: yaml
  label: QRX QRX API
  slug: qrx-qrx-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrx/openapi/qrx-qrx-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qrx.codes
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: qrx.codes
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QRX
provider_slug: qrx
slug: qrx-domain-security
source_filename: qrx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrx.codes\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qrx.codes\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrx/security/qrx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- QR Codes
- Artificial Intelligence
- Art
---
