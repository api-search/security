---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tectonicplates.app
  spf: false
hosts:
- cert_expires: Jan 11 22:47:56 2027 GMT
  host: tectonicplates.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tectonic Plates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tectonic Plates, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Tectonic Plates
provider_slug: tectonicplates-app
slug: tectonicplates-app-domain-security
source_filename: tectonicplates-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tectonicplates.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 22:47:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tectonicplates.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tectonicplates-app/security/tectonicplates-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Artificial Intelligence
- Barbell
- Workouts
- Tracking
---
