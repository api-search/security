---
api_specs:
- filename: qrsalt-barcode-api-openapi.yml
  format: yaml
  label: QRSalt Barcode API
  slug: qrsalt-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-barcode-api-openapi.yml
- filename: qrsalt-codes-api-openapi.yml
  format: yaml
  label: QRSalt Codes API
  slug: qrsalt-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-codes-api-openapi.yml
- filename: qrsalt-domains-api-openapi.yml
  format: yaml
  label: QRSalt Domains API
  slug: qrsalt-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-domains-api-openapi.yml
- filename: qrsalt-forms-api-openapi.yml
  format: yaml
  label: QRSalt Forms API
  slug: qrsalt-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-forms-api-openapi.yml
- filename: qrsalt-i-api-openapi.yml
  format: yaml
  label: QRSalt I API
  slug: qrsalt-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-i-api-openapi.yml
- filename: qrsalt-qr-api-openapi.yml
  format: yaml
  label: QRSalt Qr API
  slug: qrsalt-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-qr-api-openapi.yml
- filename: qrsalt-qrsalt-api-api-openapi.yml
  format: yaml
  label: QRSalt QRSalt API
  slug: qrsalt-qrsalt-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrsalt/openapi/qrsalt-qrsalt-api-api-openapi.yml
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
  domain: qrsalt.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 18:39:13 2027 GMT
  host: qrsalt.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  5 18:39:13 2027 GMT
  host: app.qrsalt.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: QRSalt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRSalt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QRSalt
provider_slug: qrsalt
slug: qrsalt-domain-security
source_filename: qrsalt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrsalt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.qrsalt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qrsalt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrsalt/security/qrsalt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- QR Codes
- Barcodes
- Analytics
- Dynamic Links
---
