---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: alyce.com
  spf: true
hosts:
- host: www.alyce.com
  https: false
- host: help.alyce.com
  https: false
- host: app.alyce.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alyce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alyce, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alyce
provider_slug: alyce
slug: alyce-domain-security
source_filename: alyce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alyce.com\n  https: false\n- host: help.alyce.com\n  https: false\n- host: app.alyce.com\n  https: false\ndomains:\n- domain: alyce.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alyce/security/alyce-domain-security.yml
summary_line: DMARC
tags:
- Gifting
- Corporate Gifting
- B2B
- Marketing Automation
- CRM Integration
- Account Based Marketing
- Sales Enablement
- Artificial Intelligence
- Personalization
- Direct Mail
---
