---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toughlovesec.win
  spf: true
hosts:
- host: toughlovesec.win
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tough Love Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tough Love Security, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tough Love Security
provider_slug: toughlovesec-win
slug: toughlovesec-win-domain-security
source_filename: toughlovesec-win-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toughlovesec.win\n  https: false\ndomains:\n- domain: toughlovesec.win\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toughlovesec-win/security/toughlovesec-win-domain-security.yml
summary_line: DMARC
tags:
- Security
- Penetration Testing
- Healthcare
- Artificial Intelligence
- Automation
---
