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
  domain: loopcrypto.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: loopcrypto.xyz
  https: false
  https_record:
    present: false
- host: docs.loopcrypto.xyz
  https: false
  https_record:
    present: false
- host: api.loopcrypto.xyz
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Loop Crypto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loop Crypto, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Loop Crypto
provider_slug: loop-crypto
slug: loop-crypto-domain-security
source_filename: loop-crypto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopcrypto.xyz\n  https_record:\n    present: false\n  https: false\n- host: docs.loopcrypto.xyz\n  https_record:\n    present: false\n  https: false\n- host: api.loopcrypto.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: loopcrypto.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loop-crypto/security/loop-crypto-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Stablecoins
- Web3
- Payment Processing
- Billing
- Solana
- Ethereum
---
