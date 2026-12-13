---
api_specs:
- filename: cartai-ai-openapi.yml
  format: yaml
  label: CartAI API
  slug: cartai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartai-ai/openapi/cartai-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: cartai.ai
  spf: true
hosts:
- cert_expires: Jan  5 23:59:59 2027 GMT
  host: www.cartai.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 16:56:18 2027 GMT
  host: docs.cartai.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 19:17:18 2027 GMT
  host: api.cartai.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CartAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CartAI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CartAI
provider_slug: cartai-ai
slug: cartai-ai-domain-security
source_filename: cartai-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cartai.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cartai.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:56:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cartai.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:17:18 2027 GMT\n  hsts: null\ndomains:\n- domain: cartai.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cartai-ai/security/cartai-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Payments
- Automation
- E-Commerce
- Checkout
- Agentic Commerce
- MCP
---
