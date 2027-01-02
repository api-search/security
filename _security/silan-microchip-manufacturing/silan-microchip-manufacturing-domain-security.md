---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: silan.com.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: silan.com.cn
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Silan Microchip Manufacturing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Silan Microchip Manufacturing, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Silan Microchip Manufacturing
provider_slug: silan-microchip-manufacturing
slug: silan-microchip-manufacturing-domain-security
source_filename: silan-microchip-manufacturing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: silan.com.cn\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: silan.com.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/silan-microchip-manufacturing/security/silan-microchip-manufacturing-domain-security.yml
summary_line: DMARC
tags:
- Company
- Semiconductors
- Microchip
- Manufacturing
- Electronics
---
