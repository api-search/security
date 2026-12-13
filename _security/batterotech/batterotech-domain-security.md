---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: batterotech.com
  spf: true
hosts:
- host: batterotech.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Batterotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Batterotech, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Batterotech
provider_slug: batterotech
slug: batterotech-domain-security
source_filename: batterotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: batterotech.com\n  https: false\ndomains:\n- domain: batterotech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/batterotech/security/batterotech-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
