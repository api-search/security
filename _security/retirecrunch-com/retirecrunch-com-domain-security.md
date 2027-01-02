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
  domain: retirecrunch.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 15:15:47 2027 GMT
  host: retirecrunch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RetireCrunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RetireCrunch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RetireCrunch
provider_slug: retirecrunch-com
slug: retirecrunch-com-domain-security
source_filename: retirecrunch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: retirecrunch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:15:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: retirecrunch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/retirecrunch-com/security/retirecrunch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Retirement Calculator
- Monte Carlo Simulation
- Wealth Planning
- Financial Independence
- Portfolio Rebalancer
- Swiss Pensions
- US Retirement
---
