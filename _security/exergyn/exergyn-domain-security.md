---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: exergyn.com
  spf: true
hosts:
- cert_expires: Feb 15 20:44:19 2027 GMT
  host: www.exergyn.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Exergyn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exergyn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Exergyn
provider_slug: exergyn
slug: exergyn-domain-security
source_filename: exergyn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exergyn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:44:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exergyn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exergyn/security/exergyn-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Clean Energy
- Shape Memory Alloy
- Heat Pump
- Sustainability
---
