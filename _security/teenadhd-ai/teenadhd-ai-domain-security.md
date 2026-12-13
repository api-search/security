---
api_specs:
- filename: teenadhd-ai-articles-api-openapi.yml
  format: yaml
  label: Emora Health Articles API
  slug: teenadhd-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teenadhd-ai/openapi/teenadhd-ai-articles-api-openapi.yml
- filename: teenadhd-ai-mcp-api-openapi.yml
  format: yaml
  label: Emora Health MCP API
  slug: teenadhd-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teenadhd-ai/openapi/teenadhd-ai-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: teenadhd.ai
  spf: false
hosts:
- cert_expires: Jan 16 07:22:06 2027 GMT
  host: teenadhd.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emora Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emora Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Emora Health
provider_slug: teenadhd-ai
slug: teenadhd-ai-domain-security
source_filename: teenadhd-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teenadhd.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 07:22:06 2027 GMT\n  hsts: false\ndomains:\n- domain: teenadhd.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teenadhd-ai/security/teenadhd-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Mental Health
- ADHD
- Teens
- Education
---
