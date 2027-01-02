---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: dimension-energy.com
  spf: true
hosts:
- host: dimension-energy.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dimension Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dimension Energy, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dimension Energy
provider_slug: dimension-energy
slug: dimension-energy-domain-security
source_filename: dimension-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dimension-energy.com\n  https: false\ndomains:\n- domain: dimension-energy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dimension-energy/security/dimension-energy-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
