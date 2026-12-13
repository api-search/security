---
api_specs:
- filename: aplisay-openapi.yml
  format: yaml
  label: LLM Agent API
  slug: llm-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplisay/openapi/aplisay-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: aplisay.com
  spf: true
hosts:
- cert_expires: Feb 17 13:04:02 2027 GMT
  host: aplisay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 15:20:58 2027 GMT
  host: llm-agent.aplisay.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aplisay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aplisay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aplisay
provider_slug: aplisay
slug: aplisay-domain-security
source_filename: aplisay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aplisay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:04:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: llm-agent.aplisay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:20:58 2027 GMT\n  hsts: null\ndomains:\n- domain: aplisay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aplisay/security/aplisay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Conversational AI
- Voice
- Open Source
- MIT License
---
