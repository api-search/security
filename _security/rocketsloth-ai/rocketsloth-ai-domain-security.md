---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rocketsloth.ai
  spf: true
hosts:
- cert_expires: Dec 26 00:56:43 2026 GMT
  host: rocketsloth.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rocket Sloth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocket Sloth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rocket Sloth
provider_slug: rocketsloth-ai
slug: rocketsloth-ai-domain-security
source_filename: rocketsloth-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocketsloth.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 00:56:43 2026 GMT\n  hsts: false\ndomains:\n- domain: rocketsloth.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocketsloth-ai/security/rocketsloth-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Artificial Intelligence
- Monetization
- Platform
- Publishers
---
