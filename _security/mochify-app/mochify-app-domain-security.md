---
api_specs:
- filename: mochify-app-generate-api-openapi.yml
  format: yaml
  label: mochify-app Generate API
  slug: mochify-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mochify-app/openapi/mochify-app-generate-api-openapi.yml
- filename: mochify-app-image-api-openapi.yml
  format: yaml
  label: mochify-app Image API
  slug: mochify-app-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mochify-app/openapi/mochify-app-image-api-openapi.yml
- filename: mochify-app-meta-api-openapi.yml
  format: yaml
  label: mochify-app Meta API
  slug: mochify-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mochify-app/openapi/mochify-app-meta-api-openapi.yml
- filename: mochify-app-pdf-api-openapi.yml
  format: yaml
  label: mochify-app PDF API
  slug: mochify-app-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mochify-app/openapi/mochify-app-pdf-api-openapi.yml
- filename: mochify-app-upload-api-openapi.yml
  format: yaml
  label: mochify-app Upload API
  slug: mochify-app-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mochify-app/openapi/mochify-app-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mochify.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 14:51:59 2027 GMT
  host: mochify.app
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
- cert_expires: Feb 17 14:51:59 2027 GMT
  host: api.mochify.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: mochify-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mochify-app, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: mochify-app
provider_slug: mochify-app
slug: mochify-app-domain-security
source_filename: mochify-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mochify.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:51:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mochify.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:51:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mochify.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mochify-app/security/mochify-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Image Compression
- Video Compression
- PDF compression
- Artificial Intelligence
- Privacy-Focused
---
