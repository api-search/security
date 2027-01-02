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
  dnssec: true
  dnssec_validated: true
  domain: cartesi.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun 10 05:15:52 2027 GMT
  host: cartesi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cartesi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cartesi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cartesi
provider_slug: cartesi
slug: cartesi-domain-security
source_filename: cartesi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cartesi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 05:15:52 2027 GMT\n  hsts: false\ndomains:\n- domain: cartesi.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cartesi/security/cartesi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Blockchain
- Layer 2
- Optimistic Rollups
- Ethereum
- EVM
- RISC-V
- Linux
- Virtual Machines
- Cartesi Machine
- Rollup
- Fraud Proofs
- DAVE
- Smart Contracts
- Decentralized Applications
- Web3
- Open Source
---
