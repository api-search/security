---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: softhills.net
  spf: true
hosts:
- host: softhills.net
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Soft Hills Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soft Hills, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Soft Hills
provider_slug: softhills-net
slug: softhills-net-domain-security
source_filename: softhills-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: softhills.net\n  https: false\ndomains:\n- domain: softhills.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/softhills-net/security/softhills-net-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Software
- 3D Visualization
- Digital Twin
- CAD
- South Korea
---
