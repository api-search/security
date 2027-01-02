---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: scalpstream.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 18:34:57 2027 GMT
  host: scalpstream.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 14:26:14 2027 GMT
  host: recallscout.scalpstream.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 02:46:12 2027 GMT
  host: airscout.scalpstream.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ScalpStream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScalpStream, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ScalpStream
provider_slug: scalpstream-com
slug: scalpstream-com-domain-security
source_filename: scalpstream-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scalpstream.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 18:34:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: recallscout.scalpstream.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:26:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: airscout.scalpstream.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:46:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scalpstream.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/scalpstream-com/security/scalpstream-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Agents
- A2A
- x402
- Micropayments
- MCP
- Open Data
- Product Recalls
- Air Quality
- Border Crossings
- Fuel Prices
- Market Research
- Public Safety
- Cryptocurrency
- USDC
- XRP Ledger
- llms.txt
- JSON Schema
---
