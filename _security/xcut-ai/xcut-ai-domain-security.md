---
api_specs:
- filename: xcut-ai-claude-api-openapi.yml
  format: yaml
  label: XCut AI Claude API
  slug: xcut-ai-claude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-claude-api-openapi.yml
- filename: xcut-ai-healthz-api-openapi.yml
  format: yaml
  label: XCut AI Healthz API
  slug: xcut-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-healthz-api-openapi.yml
- filename: xcut-ai-mcp-api-openapi.yml
  format: yaml
  label: XCut AI MCP API
  slug: xcut-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-mcp-api-openapi.yml
- filename: xcut-ai-well-known-api-openapi.yml
  format: yaml
  label: XCut AI .well Known API
  slug: xcut-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-well-known-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: xcut.ai
  spf: true
hosts:
- cert_expires: Feb 26 12:31:16 2027 GMT
  host: xcut.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XCut AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XCut AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: XCut AI
provider_slug: xcut-ai
slug: xcut-ai-domain-security
source_filename: xcut-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xcut.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:31:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xcut.ai\n  dnssec: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xcut-ai/security/xcut-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Content Creation
- Marketing
- Social Media
- Automation
- Company
---
