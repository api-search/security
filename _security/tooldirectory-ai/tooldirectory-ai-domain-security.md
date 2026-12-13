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
  domain: tooldirectory.ai
  spf: true
hosts:
- cert_expires: Jan  5 02:09:55 2027 GMT
  host: tooldirectory.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Tools Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Tools Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AI Tools Directory
provider_slug: tooldirectory-ai
slug: tooldirectory-ai-domain-security
source_filename: tooldirectory-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tooldirectory.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 02:09:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tooldirectory.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tooldirectory-ai/security/tooldirectory-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Directory
- Tools
- Catalog
- Comparison
---
