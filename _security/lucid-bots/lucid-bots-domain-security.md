---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lucidbots.com
  spf: true
hosts:
- cert_expires: Feb  1 09:37:19 2027 GMT
  host: www.lucidbots.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lucid Bots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lucid Bots, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lucid Bots
provider_slug: lucid-bots
slug: lucid-bots-domain-security
source_filename: lucid-bots-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lucidbots.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:37:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lucidbots.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucid-bots/security/lucid-bots-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Drones
- Cleaning
- Automation
- Software-as-a-Service
---
