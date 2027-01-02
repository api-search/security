---
api_specs:
- filename: xcatcher-top-authentication-api-openapi.yml
  format: yaml
  label: Xcatcher Authentication API
  slug: xcatcher-top-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-authentication-api-openapi.yml
- filename: xcatcher-top-compatibility-payments-api-openapi.yml
  format: yaml
  label: Xcatcher Compatibility payments API
  slug: xcatcher-top-compatibility-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-compatibility-payments-api-openapi.yml
- filename: xcatcher-top-direct-x402-api-openapi.yml
  format: yaml
  label: Xcatcher Direct x402 API
  slug: xcatcher-top-direct-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-direct-x402-api-openapi.yml
- filename: xcatcher-top-discovery-api-openapi.yml
  format: yaml
  label: Xcatcher Discovery API
  slug: xcatcher-top-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-discovery-api-openapi.yml
- filename: xcatcher-top-keys-api-openapi.yml
  format: yaml
  label: Xcatcher Keys API
  slug: xcatcher-top-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-keys-api-openapi.yml
- filename: xcatcher-top-mcp-api-openapi.yml
  format: yaml
  label: Xcatcher MCP API
  slug: xcatcher-top-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-mcp-api-openapi.yml
- filename: xcatcher-top-tasks-api-openapi.yml
  format: yaml
  label: Xcatcher Tasks API
  slug: xcatcher-top-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-tasks-api-openapi.yml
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
  domain: xcatcher.top
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 09:37:27 2027 GMT
  host: xcatcher.top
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
name: Xcatcher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xcatcher, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Xcatcher
provider_slug: xcatcher-top
slug: xcatcher-top-domain-security
source_filename: xcatcher-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xcatcher.top\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xcatcher.top\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xcatcher-top/security/xcatcher-top-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Data
- Monitoring
- X
- MCP
---
