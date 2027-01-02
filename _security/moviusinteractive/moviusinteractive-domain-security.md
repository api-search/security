---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: moviuscorp.com
  spf: true
hosts:
- host: www.moviuscorp.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moviusinteractive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moviusinteractive, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Moviusinteractive
provider_slug: moviusinteractive
slug: moviusinteractive-domain-security
source_filename: moviusinteractive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moviuscorp.com\n  https: false\ndomains:\n- domain: moviuscorp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moviusinteractive/security/moviusinteractive-domain-security.yml
summary_line: DMARC
tags:
- Company
---
