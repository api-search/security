---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: game.tv
  spf: true
hosts:
- cert_expires: Jan  5 09:41:31 2027 GMT
  host: www.game.tv
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Game.tv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Game.tv, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Game.tv
provider_slug: game-tv
slug: game-tv-domain-security
source_filename: game-tv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.game.tv\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 09:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: game.tv\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/game-tv/security/game-tv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Esports
- Content Creation
- Monetization
- Platform
---
