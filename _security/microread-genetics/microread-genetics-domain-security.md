---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microread.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.microread.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Microread Genetics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microread Genetics, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Microread Genetics
provider_slug: microread-genetics
slug: microread-genetics-domain-security
source_filename: microread-genetics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microread.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: microread.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microread-genetics/security/microread-genetics-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Biotechnology
- Genomics
- Sequencing
- Data Analysis
---
