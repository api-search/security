---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: rfix.ai
  spf: true
hosts:
- cert_expires: Feb 12 15:37:17 2027 GMT
  host: rfix.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RFix Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RFix Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: RFix Ltd
provider_slug: rfix-ai
slug: rfix-ai-domain-security
source_filename: rfix-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rfix.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:37:17 2027 GMT\n  hsts: false\ndomains:\n- domain: rfix.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rfix-ai/security/rfix-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- RF
- Simulation
- Artificial Intelligence
- Deep Tech
---
