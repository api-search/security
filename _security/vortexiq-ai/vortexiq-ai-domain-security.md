---
api_specs:
- filename: vortexiq-ai-openapi-generated.yml
  format: yaml
  label: Vortex IQ API
  slug: vortexiq-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vortexiq-ai/openapi/_ae-authored/vortexiq-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      target: www.vortexiq.ai
    published: true
  dnssec: true
  domain: vortexiq.ai
  spf: true
hosts:
- cert_expires: Feb 10 13:33:44 2027 GMT
  host: vortexiq.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vortex IQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vortex IQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vortex IQ
provider_slug: vortexiq-ai
slug: vortexiq-ai-domain-security
source_filename: vortexiq-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vortexiq.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:33:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vortexiq.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: www.vortexiq.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vortexiq-ai/security/vortexiq-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Automation
- Software-as-a-Service
- Platform
---
