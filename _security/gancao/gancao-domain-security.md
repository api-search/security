---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gancao.com
  spf: true
hosts:
- host: gancao.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 甘草医生 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 甘草医生, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 甘草医生
provider_slug: gancao
slug: gancao-domain-security
source_filename: gancao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gancao.com\n  https: false\ndomains:\n- domain: gancao.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gancao/security/gancao-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
