---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: suparelay.app
  spf: true
hosts:
- cert_expires: Feb  7 18:47:30 2027 GMT
  host: suparelay.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Suparelay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suparelay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Suparelay
provider_slug: suparelay-app
slug: suparelay-app-domain-security
source_filename: suparelay-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suparelay.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:47:30 2027 GMT\n  hsts: false\ndomains:\n- domain: suparelay.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suparelay-app/security/suparelay-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Telecommunications
- VoIP
- International Calling
- AI Integration
- Web App
---
