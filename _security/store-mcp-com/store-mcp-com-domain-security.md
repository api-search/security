---
api_specs:
- filename: store-mcp-com-openapi-generated.yml
  format: yaml
  label: Store MCP API
  slug: store-mcp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/store-mcp-com/openapi/_ae-authored/store-mcp-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: store-mcp.com
  spf: true
hosts:
- cert_expires: Feb 13 20:44:18 2027 GMT
  host: store-mcp.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Store MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Store MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Store MCP
provider_slug: store-mcp-com
slug: store-mcp-com-domain-security
source_filename: store-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: store-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:44:18 2027 GMT\n  hsts: null\ndomains:\n- domain: store-mcp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/store-mcp-com/security/store-mcp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Artificial Intelligence
- Integration
- Automation
---
