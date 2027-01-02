---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: chabaidao.com
  spf: true
hosts:
- host: chabaidao.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chabaidao Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chabaidao, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chabaidao
provider_slug: chabaidao
slug: chabaidao-domain-security
source_filename: chabaidao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chabaidao.com\n  https: false\ndomains:\n- domain: chabaidao.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chabaidao/security/chabaidao-domain-security.yml
summary_line: DMARC
tags:
- Company
---
