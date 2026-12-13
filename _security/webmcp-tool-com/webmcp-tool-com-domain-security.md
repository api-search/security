---
api_specs:
- filename: webmcp-tool-com-scan-api-openapi.yml
  format: yaml
  label: WebMCP Tool Scan API
  slug: webmcp-tool-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webmcp-tool-com/openapi/webmcp-tool-com-scan-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: webmcp-tool.com
  spf: true
hosts:
- cert_expires: Jan 24 16:05:23 2027 GMT
  host: webmcp-tool.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WebMCP Tool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebMCP Tool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WebMCP Tool
provider_slug: webmcp-tool-com
slug: webmcp-tool-com-domain-security
source_filename: webmcp-tool-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webmcp-tool.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:05:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: webmcp-tool.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webmcp-tool-com/security/webmcp-tool-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent Readiness
- WebMCP
- Remote MCP Server
- E-Commerce
- Software-as-a-Service
- Agency Tools
- Browser Tools
---
