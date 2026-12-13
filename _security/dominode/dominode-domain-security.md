---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dominode.com
  spf: true
hosts:
- host: www.dominode.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dominode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dominode, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dominode
provider_slug: dominode
slug: dominode-domain-security
source_filename: dominode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dominode.com\n  https: false\ndomains:\n- domain: dominode.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dominode/security/dominode-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Identity
- Blockchain
- Compliance
- Licensing
---
