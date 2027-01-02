---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turingq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: turingq.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TuringQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TuringQ, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TuringQ
provider_slug: turingq
slug: turingq-domain-security
source_filename: turingq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turingq.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: turingq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turingq/security/turingq-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Quantum Computing
- Photonic Chips
- Photonic Integrated Circuits
- Quantum Hardware
- Quantum Software
- Quantum Cryptography
- Semiconductors
- Research
- China
---
