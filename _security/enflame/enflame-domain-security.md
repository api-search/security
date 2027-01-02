---
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: enflame-tech.com
  spf: true
hosts:
- host: enflame-tech.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enflame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enflame, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Enflame
provider_slug: enflame
slug: enflame-domain-security
source_filename: enflame-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: enflame-tech.com\n  https: false\ndomains:\n- domain: enflame-tech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enflame/security/enflame-domain-security.yml
summary_line: DMARC
tags:
- Company
---
