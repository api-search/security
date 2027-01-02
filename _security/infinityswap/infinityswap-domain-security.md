---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitfinity.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:23:31 2027 GMT
  host: bitfinity.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 21:01:31 2027 GMT
  host: docs.bitfinity.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 18:16:55 2027 GMT
  host: mainnet.bitfinity.network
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: InfinitySwap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InfinitySwap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: InfinitySwap
provider_slug: infinityswap
slug: infinityswap-domain-security
source_filename: infinityswap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitfinity.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:23:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bitfinity.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:01:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mainnet.bitfinity.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:16:55 2027 GMT\n  hsts: null\ndomains:\n- domain: bitfinity.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinityswap/security/infinityswap-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- DeFi
- Blockchain
- Ethereum
- EVM
- Bitcoin
- Layer 2
- Internet Computer
- Smart Contracts
- JSON-RPC
- Web3
- Cryptocurrency
---
