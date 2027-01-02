---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nyppex.com
  spf: true
hosts:
- host: nyppex.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NYPPEX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NYPPEX, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NYPPEX
provider_slug: nyppex
slug: nyppex-domain-security
source_filename: nyppex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nyppex.com\n  https: false\ndomains:\n- domain: nyppex.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nyppex/security/nyppex-domain-security.yml
summary_line: DMARC
tags:
- Private Equity
- Secondary Market
- Financial Services
- Market Data
---
