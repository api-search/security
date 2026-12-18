---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: getelessar.com
  spf: true
hosts:
- host: www.getelessar.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elessar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elessar, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Elessar
provider_slug: elessar
slug: elessar-domain-security
source_filename: elessar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getelessar.com\n  https: false\ndomains:\n- domain: getelessar.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elessar/security/elessar-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Artificial Intelligence
- Developer Productivity
- Engineering Management
- Changelogs
- Reporting
- Y Combinator
---
