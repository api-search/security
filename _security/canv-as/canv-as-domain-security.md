---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: canv.as
  spf: true
hosts:
- host: canv.as
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Canvas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canvas, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Canvas
provider_slug: canv-as
slug: canv-as-domain-security
source_filename: canv-as-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: canv.as\n  https: false\ndomains:\n- domain: canv.as\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canv-as/security/canv-as-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
