---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: carboncrusher.io
  spf: true
hosts:
- host: www.carboncrusher.io
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Carbon Crusher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carbon Crusher, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Carbon Crusher
provider_slug: carbon-crusher
slug: carbon-crusher-domain-security
source_filename: carbon-crusher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carboncrusher.io\n  https: false\ndomains:\n- domain: carboncrusher.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbon-crusher/security/carbon-crusher-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Climate Tech
- Carbon Capture
- Sustainability
---
