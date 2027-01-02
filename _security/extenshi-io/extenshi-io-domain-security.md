---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - h2
      target: catalog.extenshi.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: extenshi.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Feb 16 17:34:39 2027 GMT
  host: extenshi.io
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
name: Extenshi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extenshi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Extenshi
provider_slug: extenshi-io
slug: extenshi-io-domain-security
source_filename: extenshi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: extenshi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:34:39 2027 GMT\n  hsts: false\ndomains:\n- domain: extenshi.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: catalog.extenshi.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/extenshi-io/security/extenshi-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Browser Extension
- Security
- Developer Tools
- MCP
- CLI
- Catalog
- Agent Skills
- Chrome Extensions
---
