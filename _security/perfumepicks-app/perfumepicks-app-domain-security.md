---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: perfumepicks.app
  spf: true
hosts:
- cert_expires: Feb  8 21:29:51 2027 GMT
  host: perfumepicks.app
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perfume Picks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perfume Picks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Perfume Picks
provider_slug: perfumepicks-app
slug: perfumepicks-app-domain-security
source_filename: perfumepicks-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perfumepicks.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:29:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: perfumepicks.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perfumepicks-app/security/perfumepicks-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fragrance
- iOS App
- Personalization
- Privacy
---
