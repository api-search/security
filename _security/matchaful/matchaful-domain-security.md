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
  domain: matchaful.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
hosts:
- cert_expires: Feb 22 16:14:14 2027 GMT
  host: matchaful.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 05:58:23 2027 GMT
  host: www.matchaful.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Matchaful Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Matchaful, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Matchaful
provider_slug: matchaful
slug: matchaful-domain-security
source_filename: matchaful-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: matchaful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:14:14 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: www.matchaful.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:58:23 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: matchaful.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matchaful/security/matchaful-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Matcha
- Tea
- Food and Beverage
- Consumer Packaged Goods
- E-Commerce
- Direct to Consumer
- Shopify
- Agentic Commerce
- Universal Commerce Protocol
- MCP
---
