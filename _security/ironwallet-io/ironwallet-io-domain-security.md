---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ironwallet.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
hosts:
- cert_expires: Jun 27 08:56:28 2027 GMT
  host: ironwallet.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IronWallet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IronWallet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IronWallet
provider_slug: ironwallet-io
slug: ironwallet-io-domain-security
source_filename: ironwallet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ironwallet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 27 08:56:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ironwallet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ironwallet-io/security/ironwallet-io-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Wallets
- Non-custodial
- Web3
- MCP
- AI Agents
- Blockchain
---
