---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: meicai.cn
  spf: true
hosts:
- host: meicai.cn
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Meicai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meicai, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Meicai
provider_slug: meicai
slug: meicai-domain-security
source_filename: meicai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meicai.cn\n  https: false\ndomains:\n- domain: meicai.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meicai/security/meicai-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
