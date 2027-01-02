---
api_specs:
- filename: convertapi-conversion-api-openapi.yml
  format: yaml
  label: ConvertAPI Conversion API
  slug: convertapi-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertapi/openapi/convertapi-conversion-api-openapi.yml
- filename: convertapi-file-server-api-openapi.yml
  format: yaml
  label: ConvertAPI File Server API
  slug: convertapi-file-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertapi/openapi/convertapi-file-server-api-openapi.yml
- filename: convertapi-user-api-openapi.yml
  format: yaml
  label: ConvertAPI User API
  slug: convertapi-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertapi/openapi/convertapi-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: convertapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 15:33:50 2027 GMT
  host: www.convertapi.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: v2.convertapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: eu-v2.convertapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ConvertAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConvertAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ConvertAPI
provider_slug: convertapi
slug: convertapi-domain-security
source_filename: convertapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.convertapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: v2.convertapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\n- host: eu-v2.convertapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: convertapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convertapi/security/convertapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Conversion
- PDF
- Documents
- Image
- Audio
- Video
- Ebooks
- Office Documents
- Batch Processing
---
