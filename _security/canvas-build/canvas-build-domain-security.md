---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: canvas.build
  spf: false
hosts:
- host: canvas.build
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Canvas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canvas, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Canvas
provider_slug: canvas-build
slug: canvas-build-domain-security
source_filename: canvas-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canvas.build\n  https: false\ndomains:\n- domain: canvas.build\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canvas-build/security/canvas-build-domain-security.yml
summary_line: DMARC
tags:
- Company
- Construction
- Robotics
- Drywall
- Automation
---
