---
api_specs:
- filename: supportsheep-com-mcp-api-openapi.yml
  format: yaml
  label: Supportsheep MCP API
  slug: supportsheep-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supportsheep-com/openapi/supportsheep-com-mcp-api-openapi.yml
- filename: supportsheep-com-signup-api-openapi.yml
  format: yaml
  label: Supportsheep Signup API
  slug: supportsheep-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supportsheep-com/openapi/supportsheep-com-signup-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: supportsheep.com
  spf: true
hosts:
- cert_expires: Jan 31 11:42:46 2027 GMT
  host: supportsheep.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Supportsheep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supportsheep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Supportsheep
provider_slug: supportsheep-com
slug: supportsheep-com-domain-security
source_filename: supportsheep-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supportsheep.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 11:42:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: supportsheep.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supportsheep-com/security/supportsheep-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Service
- Voice
- Chatbots
- Knowledge Base
---
