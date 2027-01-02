---
api_specs:
- filename: tuncdoc-com-docs-api-openapi.yml
  format: yaml
  label: Tunc Doc Docs API
  slug: tuncdoc-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-docs-api-openapi.yml
- filename: tuncdoc-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Doc Storage API
  slug: tuncdoc-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-storage-api-openapi.yml
- filename: tuncdoc-com-tool-api-openapi.yml
  format: yaml
  label: Tunc Doc Tool API
  slug: tuncdoc-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-tool-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: tuncdoc.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: tuncdoc.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 19:22:14 2027 GMT
  host: tuncdoc.com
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
name: Tunc Doc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tunc Doc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Tunc Doc
provider_slug: tuncdoc-com
slug: tuncdoc-com-domain-security
source_filename: tuncdoc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tuncdoc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tuncdoc.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: tuncdoc.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/tuncdoc-com/security/tuncdoc-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Documents
- Spreadsheets
- Presentations
- AI Agents
- MCP
- A2A
- Office Formats
---
