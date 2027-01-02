---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: connectparts.com.br
  spf: true
hosts:
- host: www.connectparts.com.br
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Connect Parts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Connect Parts, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Connect Parts
provider_slug: connect-parts
slug: connect-parts-domain-security
source_filename: connect-parts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.connectparts.com.br\n  https: false\ndomains:\n- domain: connectparts.com.br\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connect-parts/security/connect-parts-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
