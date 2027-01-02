---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: moovweb.com
  spf: true
hosts:
- host: www.moovweb.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moovweb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moovweb, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Moovweb
provider_slug: moovweb
slug: moovweb-domain-security
source_filename: moovweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moovweb.com\n  https: false\ndomains:\n- domain: moovweb.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moovweb/security/moovweb-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
