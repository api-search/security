---
api_specs:
- filename: photoroom-account-api-openapi.yml
  format: yaml
  label: Photoroom Account API
  slug: photoroom-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoroom/openapi/photoroom-account-api-openapi.yml
- filename: photoroom-edit-api-openapi.yml
  format: yaml
  label: Photoroom Edit API
  slug: photoroom-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoroom/openapi/photoroom-edit-api-openapi.yml
- filename: photoroom-render-api-openapi.yml
  format: yaml
  label: Photoroom Render API
  slug: photoroom-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoroom/openapi/photoroom-render-api-openapi.yml
- filename: photoroom-segment-api-openapi.yml
  format: yaml
  label: Photoroom Segment API
  slug: photoroom-segment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoroom/openapi/photoroom-segment-api-openapi.yml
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
  dnssec_validated: true
  domain: photoroom.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - notion
hosts:
- cert_expires: Jan 18 09:04:43 2027 GMT
  host: www.photoroom.com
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
- cert_expires: Feb 11 07:51:04 2027 GMT
  host: docs.photoroom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 10:42:27 2027 GMT
  host: image-api.photoroom.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Photoroom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Photoroom, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Photoroom
provider_slug: photoroom
slug: photoroom-domain-security
source_filename: photoroom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.photoroom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:04:43 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.photoroom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:51:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: image-api.photoroom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:42:27 2027 GMT\n  hsts: null\ndomains:\n- domain: photoroom.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - facebook\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/photoroom/security/photoroom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Image Editing
- Background Removal
- E-Commerce
- Visual
---
