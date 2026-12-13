---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: ant-fa.com
  spf: true
hosts:
- host: ant-fa.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aante Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aante, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aante
provider_slug: aante
slug: aante-domain-security
source_filename: aante-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ant-fa.com\n  https: false\ndomains:\n- domain: ant-fa.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aante/security/aante-domain-security.yml
summary_line: DMARC
tags:
- Company
- Industrial Automation
- Factory Automation
- Manufacturing
- Distribution
- E-Commerce
- Procurement
- Industrial Components
- China
---
