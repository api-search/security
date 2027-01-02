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
  domain: resilientpower.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: resilientpower.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resilient Power Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resilient Power Systems, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Resilient Power Systems
provider_slug: resilient-power-systems
slug: resilient-power-systems-domain-security
source_filename: resilient-power-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resilientpower.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: resilientpower.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resilient-power-systems/security/resilient-power-systems-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Power Electronics
- Energy
- Hardware
- EV Charging
- Electrical Grid
- Manufacturing
---
