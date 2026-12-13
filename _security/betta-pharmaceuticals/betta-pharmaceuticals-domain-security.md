---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bettapharma.com
  spf: true
hosts:
- host: en.bettapharma.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Betta Pharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Betta Pharmaceuticals, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Betta Pharmaceuticals
provider_slug: betta-pharmaceuticals
slug: betta-pharmaceuticals-domain-security
source_filename: betta-pharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.bettapharma.com\n  https: false\ndomains:\n- domain: bettapharma.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betta-pharmaceuticals/security/betta-pharmaceuticals-domain-security.yml
summary_line: DMARC
tags:
- Company
---
