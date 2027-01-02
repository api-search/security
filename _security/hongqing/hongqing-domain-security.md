---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: hongqing.tech
  spf: true
hosts:
- host: hongqing.tech
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hongqing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hongqing, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hongqing
provider_slug: hongqing
slug: hongqing-domain-security
source_filename: hongqing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hongqing.tech\n  https: false\ndomains:\n- domain: hongqing.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hongqing/security/hongqing-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
