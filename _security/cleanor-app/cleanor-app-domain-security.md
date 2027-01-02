---
api_specs:
- filename: cleanor-app-optimize-api-openapi.yml
  format: yaml
  label: Cleanor Research Labs Optimize API
  slug: cleanor-app-optimize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanor-app/openapi/cleanor-app-optimize-api-openapi.yml
- filename: cleanor-app-placeholder-api-openapi.yml
  format: yaml
  label: Cleanor Research Labs Placeholder API
  slug: cleanor-app-placeholder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanor-app/openapi/cleanor-app-placeholder-api-openapi.yml
- filename: cleanor-app-qr-svg-api-openapi.yml
  format: yaml
  label: Cleanor Research Labs Qr.svg API
  slug: cleanor-app-qr-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanor-app/openapi/cleanor-app-qr-svg-api-openapi.yml
- filename: cleanor-app-tools-api-openapi.yml
  format: yaml
  label: Cleanor Research Labs Tools API
  slug: cleanor-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanor-app/openapi/cleanor-app-tools-api-openapi.yml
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
  domain: cleanor.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 09:02:24 2027 GMT
  host: cleanor.app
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
- cert_expires: Jan 29 09:02:24 2027 GMT
  host: mcp.cleanor.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cleanor Research Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cleanor Research Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cleanor Research Labs
provider_slug: cleanor-app
slug: cleanor-app-domain-security
source_filename: cleanor-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cleanor.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:02:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.cleanor.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:02:24 2027 GMT\n  hsts: false\ndomains:\n- domain: cleanor.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cleanor-app/security/cleanor-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tools
- Image Processing
- Browser
- Free
---
