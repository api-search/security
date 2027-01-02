---
api_specs:
- filename: assistant-ui-openapi-generated.yml
  format: yaml
  label: Assistant Cloud API
  slug: assistant-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assistant-ui/openapi/_ae-authored/assistant-ui-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: assistant-ui.com
  spf: true
hosts:
- cert_expires: Feb 16 08:13:43 2027 GMT
  host: assistant-ui.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: assistant-ui Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for assistant-ui, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: assistant-ui
provider_slug: assistant-ui
slug: assistant-ui-domain-security
source_filename: assistant-ui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assistant-ui.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: assistant-ui.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assistant-ui/security/assistant-ui-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Chat
- React
- TypeScript
- Open Source
- Generative UI
- Developer Tools
- Frontend
---
