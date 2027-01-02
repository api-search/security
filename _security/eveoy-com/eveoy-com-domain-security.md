---
api_specs:
- filename: eveoy-com-mcp-api-openapi.yml
  format: yaml
  label: Eveoy MCP API
  slug: eveoy-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eveoy-com/openapi/eveoy-com-mcp-api-openapi.yml
- filename: eveoy-com-order-api-openapi.yml
  format: yaml
  label: Eveoy Order API
  slug: eveoy-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eveoy-com/openapi/eveoy-com-order-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eveoy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 17:16:09 2027 GMT
  host: www.eveoy.com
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
- cert_expires: Feb 14 23:57:31 2027 GMT
  host: mcp.eveoy.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eveoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eveoy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Eveoy
provider_slug: eveoy-com
slug: eveoy-com-domain-security
source_filename: eveoy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eveoy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:16:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.eveoy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:57:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: eveoy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eveoy-com/security/eveoy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Photos
- In Store Sampling
- Buy and Try
- Marketing
- Retail
---
