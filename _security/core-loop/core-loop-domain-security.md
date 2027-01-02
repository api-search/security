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
  domain: coreloop.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coreloop.gg
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 13:46:20 2027 GMT
  host: coreloop.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: coreloop.gg
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Core Loop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Core Loop, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Core Loop
provider_slug: core-loop
slug: core-loop-domain-security
source_filename: core-loop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coreloop.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:46:20 2027 GMT\n  hsts: false\n- host: coreloop.gg\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: coreloop.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: coreloop.gg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/core-loop/security/core-loop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Games
- Gaming
- Game Studio
- MMO
- Web3
- Blockchain
- NFT
- Virtual Economy
- Artificial Intelligence
---
