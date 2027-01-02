---
api_specs:
- filename: ireceipt-pro-jpg-api-openapi.yml
  format: yaml
  label: ireceipt-pro /jpg API
  slug: ireceipt-pro-jpg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ireceipt-pro/openapi/ireceipt-pro-jpg-api-openapi.yml
- filename: ireceipt-pro-pdf-api-openapi.yml
  format: yaml
  label: ireceipt-pro /pdf API
  slug: ireceipt-pro-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ireceipt-pro/openapi/ireceipt-pro-pdf-api-openapi.yml
- filename: ireceipt-pro-ping-api-openapi.yml
  format: yaml
  label: ireceipt-pro /ping API
  slug: ireceipt-pro-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ireceipt-pro/openapi/ireceipt-pro-ping-api-openapi.yml
- filename: ireceipt-pro-png-api-openapi.yml
  format: yaml
  label: ireceipt-pro /png API
  slug: ireceipt-pro-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ireceipt-pro/openapi/ireceipt-pro-png-api-openapi.yml
- filename: ireceipt-pro-webp-api-openapi.yml
  format: yaml
  label: ireceipt-pro /webp API
  slug: ireceipt-pro-webp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ireceipt-pro/openapi/ireceipt-pro-webp-api-openapi.yml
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
  domain: ireceipt.pro
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 12:45:09 2027 GMT
  host: ireceipt.pro
  hsts: false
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
- cert_expires: Jan 21 15:32:55 2027 GMT
  host: api.ireceipt.pro
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ireceipt-pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ireceipt-pro, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ireceipt-pro
provider_slug: ireceipt-pro
slug: ireceipt-pro-domain-security
source_filename: ireceipt-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ireceipt.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:45:09 2027 GMT\n  hsts: false\n- host: api.ireceipt.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:32:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: ireceipt.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ireceipt-pro/security/ireceipt-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PDF
- Image Generation
- Templates
---
