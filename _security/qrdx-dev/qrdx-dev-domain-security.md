---
api_specs:
- filename: qrdx-dev-ai-art-api-openapi.yml
  format: yaml
  label: QRdx AI art API
  slug: qrdx-dev-ai-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-ai-art-api-openapi.yml
- filename: qrdx-dev-barcodes-api-openapi.yml
  format: yaml
  label: QRdx Barcodes API
  slug: qrdx-dev-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-barcodes-api-openapi.yml
- filename: qrdx-dev-codes-api-openapi.yml
  format: yaml
  label: QRdx Codes API
  slug: qrdx-dev-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-codes-api-openapi.yml
- filename: qrdx-dev-community-api-openapi.yml
  format: yaml
  label: QRdx Community API
  slug: qrdx-dev-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-community-api-openapi.yml
- filename: qrdx-dev-conversions-api-openapi.yml
  format: yaml
  label: QRdx Conversions API
  slug: qrdx-dev-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-conversions-api-openapi.yml
- filename: qrdx-dev-hooks-api-openapi.yml
  format: yaml
  label: QRdx Hooks API
  slug: qrdx-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-hooks-api-openapi.yml
- filename: qrdx-dev-path-aliases-api-openapi.yml
  format: yaml
  label: QRdx Path aliases API
  slug: qrdx-dev-path-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-path-aliases-api-openapi.yml
- filename: qrdx-dev-profile-api-openapi.yml
  format: yaml
  label: QRdx Profile API
  slug: qrdx-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-profile-api-openapi.yml
- filename: qrdx-dev-qr-images-api-openapi.yml
  format: yaml
  label: QRdx QR images API
  slug: qrdx-dev-qr-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-qr-images-api-openapi.yml
- filename: qrdx-dev-scans-api-openapi.yml
  format: yaml
  label: QRdx Scans API
  slug: qrdx-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-scans-api-openapi.yml
- filename: qrdx-dev-themes-api-openapi.yml
  format: yaml
  label: QRdx Themes API
  slug: qrdx-dev-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-themes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: qrdx.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 18 15:17:44 2027 GMT
  host: qrdx.dev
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
name: QRdx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRdx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: QRdx
provider_slug: qrdx-dev
slug: qrdx-dev-domain-security
source_filename: qrdx-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrdx.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 15:17:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qrdx.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrdx-dev/security/qrdx-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Barcodes
- Analytics
- Open Source
- MCP
- REST API
---
