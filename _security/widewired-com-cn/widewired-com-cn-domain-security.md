---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: widewired.com.cn
  spf: true
hosts:
- host: widewired.com.cn
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: widewired-com-cn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for widewired-com-cn, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: widewired-com-cn
provider_slug: widewired-com-cn
slug: widewired-com-cn-domain-security
source_filename: widewired-com-cn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: widewired.com.cn\n  https: false\ndomains:\n- domain: widewired.com.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/widewired-com-cn/security/widewired-com-cn-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
