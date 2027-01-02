---
api_specs:
- filename: mytesla-io-api-openapi.json
  format: json
  label: mytesla.io Api API
  slug: mytesla-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mytesla-io/openapi/_original/mytesla-io-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mcp.mytesla.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mytesla.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 24 19:54:13 2027 GMT
  host: mytesla.io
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
- cert_expires: Jan 24 19:54:13 2027 GMT
  host: mcp.mytesla.io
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
name: Embay, LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Embay, LLC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Embay, LLC
provider_slug: mytesla-io
slug: mytesla-io-domain-security
source_filename: mytesla-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mytesla.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:54:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.mytesla.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:54:13 2027 GMT\n  hsts: null\ndomains:\n- domain: mytesla.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.mytesla.io\n \
  \     alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mytesla-io/security/mytesla-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Automotive
- Tesla
- MCP
---
