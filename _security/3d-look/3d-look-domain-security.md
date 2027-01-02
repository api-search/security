---
api_specs:
- filename: 3d-look-persons-api-openapi.yml
  format: yaml
  label: 3DLOOK Persons API
  slug: 3d-look-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3d-look/openapi/3d-look-persons-api-openapi.yml
- filename: 3d-look-rest-auth-api-openapi.yml
  format: yaml
  label: 3DLOOK Rest Auth API
  slug: 3d-look-rest-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3d-look/openapi/3d-look-rest-auth-api-openapi.yml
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
  domain: 3dlook.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 3dlook.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 04:25:32 2027 GMT
  host: 3dlook.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: docs.fitxpress.3dlook.me
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 21:34:23 2027 GMT
  host: backend.fitxpress.3dlook.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 3DLOOK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3DLOOK, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 3DLOOK
provider_slug: 3d-look
slug: 3d-look-domain-security
source_filename: 3d-look-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 3dlook.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:25:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fitxpress.3dlook.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\n- host: backend.fitxpress.3dlook.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:34:23 2027 GMT\n  hsts: null\ndomains:\n- domain: 3dlook.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ 3dlook.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3d-look/security/3d-look-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Body Measurement
- Computer Vision
- Artificial Intelligence
- Apparel
- Fashion Technology
- Health and Fitness
- Sizing
- 3D Body Scanning
- SDK
---
