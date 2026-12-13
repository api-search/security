---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: gyldenpharma.com
  spf: true
hosts:
- host: www.gyldenpharma.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gylden Pharma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gylden Pharma, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gylden Pharma
provider_slug: gylden-pharma
slug: gylden-pharma-domain-security
source_filename: gylden-pharma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gyldenpharma.com\n  https: false\ndomains:\n- domain: gyldenpharma.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gylden-pharma/security/gylden-pharma-domain-security.yml
summary_line: DMARC
tags:
- Company
- Biotechnology
- Therapeutics
- Microneedle
- Vaccines
---
