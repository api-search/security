---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: superfact.ai
  spf: true
hosts:
- cert_expires: Dec 25 13:07:41 2026 GMT
  host: superfact.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Superfact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superfact, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Superfact
provider_slug: superfact-ai
slug: superfact-ai-domain-security
source_filename: superfact-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superfact.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 13:07:41 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: superfact.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superfact-ai/security/superfact-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Knowledge Sharing
- Collaboration
- Templates
- Private Default
---
