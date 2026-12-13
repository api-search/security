---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: progeofde.tech
  spf: true
hosts:
- cert_expires: Jan  5 09:07:53 2027 GMT
  host: progeofde.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VPS Deals Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VPS Deals Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VPS Deals Hub
provider_slug: progeofde-tech
slug: progeofde-tech-domain-security
source_filename: progeofde-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: progeofde.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 09:07:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: progeofde.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/progeofde-tech/security/progeofde-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Hosting
- VPS
- Cloud
- Deals
- Comparison
---
