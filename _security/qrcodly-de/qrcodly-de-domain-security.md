---
api_specs:
- filename: qrcodly-de-analytics-api-openapi.yml
  format: yaml
  label: QRcodly Analytics API
  slug: qrcodly-de-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-analytics-api-openapi.yml
- filename: qrcodly-de-public-api-openapi.yml
  format: yaml
  label: QRcodly Public API
  slug: qrcodly-de-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-public-api-openapi.yml
- filename: qrcodly-de-qr-code-sharing-api-openapi.yml
  format: yaml
  label: QRcodly QR Code Sharing API
  slug: qrcodly-de-qr-code-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-qr-code-sharing-api-openapi.yml
- filename: qrcodly-de-qr-codes-api-openapi.yml
  format: yaml
  label: QRcodly QR Codes API
  slug: qrcodly-de-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-qr-codes-api-openapi.yml
- filename: qrcodly-de-short-urls-api-openapi.yml
  format: yaml
  label: QRcodly Short URLs API
  slug: qrcodly-de-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-short-urls-api-openapi.yml
- filename: qrcodly-de-tags-api-openapi.yml
  format: yaml
  label: QRcodly Tags API
  slug: qrcodly-de-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-tags-api-openapi.yml
- filename: qrcodly-de-templates-api-openapi.yml
  format: yaml
  label: QRcodly Templates API
  slug: qrcodly-de-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcodly-de/openapi/qrcodly-de-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: qrcodly.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 19 22:28:54 2027 GMT
  host: qrcodly.de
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
- cert_expires: Feb 19 22:28:54 2027 GMT
  host: www.qrcodly.de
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
- cert_expires: Jan 16 20:41:36 2027 GMT
  host: api.qrcodly.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QRcodly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRcodly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: QRcodly
provider_slug: qrcodly-de
slug: qrcodly-de-domain-security
source_filename: qrcodly-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrcodly.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:28:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.qrcodly.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:28:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.qrcodly.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:41:36 2027 GMT\n  hsts: null\ndomains:\n- domain: qrcodly.de\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrcodly-de/security/qrcodly-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- QR Codes
- URL Shorteners
- Analytics
- Open Source
---
