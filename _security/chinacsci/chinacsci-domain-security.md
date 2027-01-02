---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: chinacsci.com
  spf: true
hosts:
- host: chinacsci.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chinacsci Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chinacsci, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Chinacsci
provider_slug: chinacsci
slug: chinacsci-domain-security
source_filename: chinacsci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chinacsci.com\n  https: false\ndomains:\n- domain: chinacsci.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinacsci/security/chinacsci-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Technology
- Data
- Services
---
