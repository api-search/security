---
api_specs:
- filename: velvetloop-app-openapi.yml
  format: yaml
  label: VelvetLoop Public API
  slug: velvetloop-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velvetloop-app/openapi/velvetloop-app-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: velvetloop.app
  spf: true
hosts:
- cert_expires: Mar  9 09:44:50 2027 GMT
  host: velvetloop.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VelvetLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VelvetLoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VelvetLoop
provider_slug: velvetloop-app
slug: velvetloop-app-domain-security
source_filename: velvetloop-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: velvetloop.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:44:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: velvetloop.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/velvetloop-app/security/velvetloop-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Generative AI
- Image Generation
- Video Generation
- Creator Economy
- MCP
- Content Creation
---
