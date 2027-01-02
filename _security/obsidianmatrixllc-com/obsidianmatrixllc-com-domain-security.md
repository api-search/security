---
api_specs:
- filename: obsidianmatrixllc-com-plans-api-openapi.yml
  format: yaml
  label: Obsidian Matrix LLC Plans API
  slug: obsidianmatrixllc-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianmatrixllc-com/openapi/obsidianmatrixllc-com-plans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: obsidianmatrixllc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 00:11:34 2027 GMT
  host: obsidianmatrixllc.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Obsidian Matrix LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obsidian Matrix LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Obsidian Matrix LLC
provider_slug: obsidianmatrixllc-com
slug: obsidianmatrixllc-com-domain-security
source_filename: obsidianmatrixllc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obsidianmatrixllc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:11:34 2027 GMT\n  hsts: false\ndomains:\n- domain: obsidianmatrixllc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obsidianmatrixllc-com/security/obsidianmatrixllc-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Website Audit
- Contractors
- MCP
- A2A
- x402
- Payments
- SEO
---
