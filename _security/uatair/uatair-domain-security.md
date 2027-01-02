---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: uatair.com
  spf: true
hosts:
- host: www.uatair.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 联合飞机集团 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 联合飞机集团, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 联合飞机集团
provider_slug: uatair
slug: uatair-domain-security
source_filename: uatair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uatair.com\n  https: false\ndomains:\n- domain: uatair.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uatair/security/uatair-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Aerial Data
- Drone Analytics
- Artificial Intelligence
- Cloud Platform
---
