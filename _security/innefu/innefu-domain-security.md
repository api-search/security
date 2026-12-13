---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: innefu.com
  spf: true
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: innefu.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Innefu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Innefu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Innefu
provider_slug: innefu
slug: innefu-domain-security
source_filename: innefu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: innefu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: innefu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/innefu/security/innefu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Intelligence Fusion
- Predictive Policing
- Digital Forensics
- Financial Fraud Detection
- OSINT
- Multi-Factor Authentication
- Surveillance Analytics
- AI Security
---
