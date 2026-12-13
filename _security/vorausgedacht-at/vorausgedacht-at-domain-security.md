---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vorausgedacht.at
  spf: true
hosts:
- cert_expires: Jan  9 11:09:50 2027 GMT
  host: vorausgedacht.at
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: voraus gedacht Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for voraus gedacht, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: voraus gedacht
provider_slug: vorausgedacht-at
slug: vorausgedacht-at-domain-security
source_filename: vorausgedacht-at-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vorausgedacht.at\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 11:09:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vorausgedacht.at\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vorausgedacht-at/security/vorausgedacht-at-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Finance
- Precious Metals
- Insurance
- Energy
- Education
---
