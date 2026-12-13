---
api_specs:
- filename: tellers-ai-accepts-api-key-api-openapi.yml
  format: yaml
  label: Tellers Accepts API Key API
  slug: tellers-ai-accepts-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tellers-ai/openapi/tellers-ai-accepts-api-key-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tellers.ai
  spf: true
hosts:
- cert_expires: Feb 13 16:51:29 2027 GMT
  host: tellers.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tellers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tellers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tellers
provider_slug: tellers-ai
slug: tellers-ai-domain-security
source_filename: tellers-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tellers.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tellers.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tellers-ai/security/tellers-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Editing
- AI Generation
- Creators
- Studio
- Media Production
---
