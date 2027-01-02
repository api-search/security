---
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
  domain: bestprice.gr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- host: bestprice.gr
  https: false
  https_record:
    present: false
- host: www.bestprice.gr
  https: false
  https_record:
    alpn:
    - h3
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
- host: mcp.bestprice.gr
  https: false
  https_record:
    alpn:
    - h3
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BestPrice Agent Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BestPrice Agent Commerce, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BestPrice Agent Commerce
provider_slug: bestprice
slug: bestprice-domain-security
source_filename: bestprice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bestprice.gr\n  https_record:\n    present: false\n  https: false\n- host: www.bestprice.gr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    - http/1.1\n    ech: false\n  https: false\n- host: mcp.bestprice.gr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    - http/1.1\n    ech: false\n  https: false\ndomains:\n- domain: bestprice.gr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bestprice/security/bestprice-domain-security.yml
summary_line: DMARC
tags:
- Shopping
- Price Comparison
- E-Commerce
- Retail
- MCP
- WebMCP
- Agentic Commerce
- Greece
- Product Recommendations
- Shopping Decisions
- Delivered Price
---
