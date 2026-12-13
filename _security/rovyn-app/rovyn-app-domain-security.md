---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rovyn.app
  spf: false
hosts:
- cert_expires: Dec 28 16:34:33 2026 GMT
  host: rovyn.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rovyn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rovyn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Rovyn
provider_slug: rovyn-app
slug: rovyn-app-domain-security
source_filename: rovyn-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rovyn.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 16:34:33 2026 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: rovyn.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rovyn-app/security/rovyn-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Podcasts
- Curation
- Privacy
- Assistant
---
