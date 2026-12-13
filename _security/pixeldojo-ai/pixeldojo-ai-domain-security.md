---
api_specs:
- filename: pixeldojo-ai-openapi.yml
  format: yaml
  label: PixelDojo API
  slug: pixeldojo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixeldojo-ai/openapi/pixeldojo-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: pixeldojo.ai
  spf: true
hosts:
- cert_expires: Feb 15 16:01:26 2027 GMT
  host: pixeldojo.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  5 06:18:47 2027 GMT
  host: cdn.pixeldojo.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PixelDojo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PixelDojo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PixelDojo
provider_slug: pixeldojo-ai
slug: pixeldojo-ai-domain-security
source_filename: pixeldojo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixeldojo.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:01:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cdn.pixeldojo.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 06:18:47 2027 GMT\n  hsts: null\ndomains:\n- domain: pixeldojo.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixeldojo-ai/security/pixeldojo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Creative Platform
- Subscription
- MCP
- Pay-as-you-go
---
