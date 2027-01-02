---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: momentum.space
  spf: true
hosts:
- host: momentum.space
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momentus Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momentus Space, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Momentus Space
provider_slug: momentus-space
slug: momentus-space-domain-security
source_filename: momentus-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: momentum.space\n  https: false\ndomains:\n- domain: momentum.space\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momentus-space/security/momentus-space-domain-security.yml
summary_line: DNSSEC
tags:
- Space
- Transportation
- In‑Space Services
- Satellite
- Logistics
---
