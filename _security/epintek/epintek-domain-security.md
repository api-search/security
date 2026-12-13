---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: epintek.com
  spf: true
hosts:
- host: www.epintek.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Epintek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Epintek, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Epintek
provider_slug: epintek
slug: epintek-domain-security
source_filename: epintek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.epintek.com\n  https: false\ndomains:\n- domain: epintek.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epintek/security/epintek-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
