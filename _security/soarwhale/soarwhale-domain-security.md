---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soarwhale.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: soarwhale.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Soarwhale (Jiangsu Shiwei Technology) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soarwhale (Jiangsu Shiwei Technology), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Soarwhale (Jiangsu Shiwei Technology)
provider_slug: soarwhale
slug: soarwhale-domain-security
source_filename: soarwhale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soarwhale.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: soarwhale.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soarwhale/security/soarwhale-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Automotive
- Electric Vehicles
- Power Electronics
- On-Board Chargers
- Manufacturing
- China
---
