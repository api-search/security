---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: semidrive.com
  spf: true
hosts:
- host: semidrive.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Semidrive Com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semidrive Com, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Semidrive Com
provider_slug: semidrive-com
slug: semidrive-com-domain-security
source_filename: semidrive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semidrive.com\n  https: false\ndomains:\n- domain: semidrive.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semidrive-com/security/semidrive-com-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Automotive SoC
- MCU
---
