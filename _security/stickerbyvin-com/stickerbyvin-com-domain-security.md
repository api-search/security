---
api_specs:
- filename: stickerbyvin-com-bulk-api-openapi.yml
  format: yaml
  label: StickerByVIN Bulk API
  slug: stickerbyvin-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-bulk-api-openapi.yml
- filename: stickerbyvin-com-vin-decode-api-openapi.yml
  format: yaml
  label: StickerByVIN VIN decode API
  slug: stickerbyvin-com-vin-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-vin-decode-api-openapi.yml
- filename: stickerbyvin-com-window-sticker-api-openapi.yml
  format: yaml
  label: StickerByVIN Window sticker API
  slug: stickerbyvin-com-window-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-window-sticker-api-openapi.yml
- filename: stickerbyvin-com-account-api-openapi.yml
  format: yaml
  label: StickerByVIN Account API
  slug: stickerbyvin-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-account-api-openapi.yml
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
  domain: stickerbyvin.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 21:07:04 2027 GMT
  host: stickerbyvin.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StickerByVIN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StickerByVIN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: StickerByVIN
provider_slug: stickerbyvin-com
slug: stickerbyvin-com-domain-security
source_filename: stickerbyvin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stickerbyvin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:07:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stickerbyvin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stickerbyvin-com/security/stickerbyvin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- VIN
- Automotive
- Data API
- Window sticker
---
