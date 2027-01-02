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
  domain: skimguard.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 10:51:03 2027 GMT
  host: skimguard.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:51:03 2027 GMT
  host: mcp.skimguard.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SkimGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkimGuard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SkimGuard
provider_slug: skimguard-io
slug: skimguard-io-domain-security
source_filename: skimguard-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skimguard.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: mcp.skimguard.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: skimguard.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skimguard-io/security/skimguard-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payment Security
- Fraud Prevention
- Card Skimming
- Retail
- PCI DSS
- MCP
- Mobile App
---
