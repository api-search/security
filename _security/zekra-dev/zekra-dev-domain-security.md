---
api_specs:
- filename: zekra-dev-account-api-openapi.yml
  format: yaml
  label: Zekra Account API
  slug: zekra-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zekra-dev/openapi/zekra-dev-account-api-openapi.yml
- filename: zekra-dev-admin-api-openapi.yml
  format: yaml
  label: Zekra Admin API
  slug: zekra-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zekra-dev/openapi/zekra-dev-admin-api-openapi.yml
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
  domain: zekra.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 03:56:04 2027 GMT
  host: zekra.dev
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
- cert_expires: Feb 15 03:56:04 2027 GMT
  host: mcp.zekra.dev
  hsts: null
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
name: Zekra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zekra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Zekra
provider_slug: zekra-dev
slug: zekra-dev-domain-security
source_filename: zekra-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zekra.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:56:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.zekra.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:56:04 2027 GMT\n  hsts: null\ndomains:\n- domain: zekra.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zekra-dev/security/zekra-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Memory
- MCP
- Vector Search
- Open Source
---
