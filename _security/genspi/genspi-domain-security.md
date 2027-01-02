---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: genspi.com
  spf: false
hosts:
- host: genspi.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genspi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genspi, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Genspi
provider_slug: genspi
slug: genspi-domain-security
source_filename: genspi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genspi.com\n  https: false\ndomains:\n- domain: genspi.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genspi/security/genspi-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Artificial Intelligence
- AGI
- Digital Twin
- World Model
---
