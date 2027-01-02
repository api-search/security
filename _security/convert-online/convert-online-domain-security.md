---
api_specs:
- filename: convert-online-catalogue-api-openapi.yml
  format: yaml
  label: Convert.Online Catalogue API
  slug: convert-online-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-catalogue-api-openapi.yml
- filename: convert-online-downloads-api-openapi.yml
  format: yaml
  label: Convert.Online Downloads API
  slug: convert-online-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-downloads-api-openapi.yml
- filename: convert-online-imports-api-openapi.yml
  format: yaml
  label: Convert.Online Imports API
  slug: convert-online-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-imports-api-openapi.yml
- filename: convert-online-jobs-api-openapi.yml
  format: yaml
  label: Convert.Online Jobs API
  slug: convert-online-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-jobs-api-openapi.yml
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
  domain: convert.online
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  3 07:48:42 2027 GMT
  host: convert.online
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  1 16:59:37 2027 GMT
  host: api.convert.online
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Convert.Online Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convert.Online, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Convert.Online
provider_slug: convert-online
slug: convert-online-domain-security
source_filename: convert-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: convert.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:48:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.convert.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:59:37 2027 GMT\n  hsts: null\ndomains:\n- domain: convert.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convert-online/security/convert-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- File Conversion
- Document Conversion
- Image Conversion
- Video Conversion
- Audio Conversion
- OCR
- MCP
---
