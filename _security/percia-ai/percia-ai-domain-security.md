---
api_specs:
- filename: percia-ai-openapi.yml
  format: yaml
  label: Percia API
  slug: percia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percia-ai/openapi/percia-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: percia.ai
  spf: true
hosts:
- cert_expires: Jan 31 15:28:01 2027 GMT
  host: www.percia.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Percia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Percia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Percia
provider_slug: percia-ai
slug: percia-ai-domain-security
source_filename: percia-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.percia.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:28:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: percia.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/percia-ai/security/percia-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Computer Vision
- Camera
- Video Monitoring
- AI Agents
- Webhook
- MCP
---
