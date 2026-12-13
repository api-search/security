---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: easop.com
  spf: true
hosts:
- host: www.easop.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Easop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easop, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Easop
provider_slug: easop
slug: easop-domain-security
source_filename: easop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easop.com\n  https: false\ndomains:\n- domain: easop.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easop/security/easop-domain-security.yml
summary_line: DMARC
tags:
- Company
- Applicative Saas
- Equity Compensation
- Stock Options
- Human Resources
- Legal Operations
- Global Compliance
- Cap Table
---
