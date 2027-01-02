---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: huaqin.com
  spf: true
hosts:
- host: huaqin.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Huaqin Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huaqin Technology, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Huaqin Technology
provider_slug: huaqin-technology
slug: huaqin-technology-domain-security
source_filename: huaqin-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: huaqin.com\n  https: false\ndomains:\n- domain: huaqin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huaqin-technology/security/huaqin-technology-domain-security.yml
summary_line: DMARC
tags:
- ODM
- AIoT
---
