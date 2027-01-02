---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: firstsupport.ai
  spf: true
hosts:
- host: firstsupport.ai
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FirstSupport.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FirstSupport.ai, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FirstSupport.ai
provider_slug: firstsupportai
slug: firstsupportai-domain-security
source_filename: firstsupportai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firstsupport.ai\n  https: false\ndomains:\n- domain: firstsupport.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/firstsupportai/security/firstsupportai-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
