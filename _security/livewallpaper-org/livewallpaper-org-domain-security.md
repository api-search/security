---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: livewallpaper.org
  spf: true
hosts:
- cert_expires: Feb 22 01:52:31 2027 GMT
  host: livewallpaper.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Live Wallpaper Maker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Live Wallpaper Maker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Live Wallpaper Maker
provider_slug: livewallpaper-org
slug: livewallpaper-org-domain-security
source_filename: livewallpaper-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: livewallpaper.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 01:52:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: livewallpaper.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livewallpaper-org/security/livewallpaper-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Wallpaper
- Wallpaper
- Image Generation
- Mobile
---
