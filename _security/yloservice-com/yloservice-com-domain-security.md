---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: yloservice.com
  spf: true
hosts:
- host: yloservice.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YloService Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YloService, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: YloService
provider_slug: yloservice-com
slug: yloservice-com-domain-security
source_filename: yloservice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yloservice.com\n  https: false\ndomains:\n- domain: yloservice.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yloservice-com/security/yloservice-com-domain-security.yml
summary_line: DMARC
tags:
- Marketplace
- Services
- Mobile App
- Local Discovery
- Multilingual
---
