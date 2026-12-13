---
api_specs:
- filename: glama-ai-openapi-generated.yml
  format: yaml
  label: Glama API
  slug: glama-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glama-ai/openapi/_ae-authored/glama-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: glama.ai
  spf: true
hosts:
- cert_expires: Jan 30 22:47:38 2027 GMT
  host: www.glama.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:22:04 2027 GMT
  host: glama.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: gateway.glama.ai
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Glama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glama, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Glama
provider_slug: glama-ai
slug: glama-ai-domain-security
source_filename: glama-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.glama.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:47:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: glama.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:22:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.glama.ai\n  https: false\ndomains:\n- domain: glama.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glama-ai/security/glama-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- MCP
- LLM Gateway
- MCP Gateway
- MCP Marketplace
- AI Workspace
- Multi-Provider
- OAuth
- Observability
- Authentication
---
