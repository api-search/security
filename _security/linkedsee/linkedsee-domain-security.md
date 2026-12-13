---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: linkedsee.com
  spf: true
hosts:
- host: linkedsee.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LinkedSee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinkedSee, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LinkedSee
provider_slug: linkedsee
slug: linkedsee-domain-security
source_filename: linkedsee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linkedsee.com\n  https: false\ndomains:\n- domain: linkedsee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkedsee/security/linkedsee-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Artificial Intelligence
- Security
- Audit
- Enterprise
---
