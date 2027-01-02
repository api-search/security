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
  domain: wishblock.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: wishblock.net
  https: false
  https_record:
    present: false
- host: www.wishblock.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wishblock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wishblock, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wishblock
provider_slug: wishblock-net
slug: wishblock-net-domain-security
source_filename: wishblock-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wishblock.net\n  https_record:\n    present: false\n  https: false\n- host: www.wishblock.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wishblock.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wishblock-net/security/wishblock-net-domain-security.yml
summary_line: DMARC
tags:
- Minecraft hosting
- Server hosting
- Free Hosting
---
