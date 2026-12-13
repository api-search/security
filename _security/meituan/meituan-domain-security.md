---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: meituan.com
  spf: true
hosts:
- host: meituan.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Meituan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meituan, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Meituan
provider_slug: meituan
slug: meituan-domain-security
source_filename: meituan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meituan.com\n  https: false\ndomains:\n- domain: meituan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meituan/security/meituan-domain-security.yml
summary_line: DMARC
tags:
- Company
- Technology
- Food Delivery
- Local Services
- E-Commerce
- Super App
- Logistics
- China
- Restaurant
---
