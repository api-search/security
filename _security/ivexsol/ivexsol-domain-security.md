---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: ivexsol.com
  spf: true
hosts:
- host: www.ivexsol.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: iVexSol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iVexSol, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: iVexSol
provider_slug: ivexsol
slug: ivexsol-domain-security
source_filename: ivexsol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ivexsol.com\n  https: false\ndomains:\n- domain: ivexsol.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ivexsol/security/ivexsol-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Technology
- Data Integration
- Platform
---
