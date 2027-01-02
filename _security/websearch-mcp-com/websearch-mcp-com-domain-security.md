---
api_specs:
- filename: websearch-mcp-com-feedback-api-openapi.yml
  format: yaml
  label: Web Search MCP Feedback API
  slug: websearch-mcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websearch-mcp-com/openapi/websearch-mcp-com-feedback-api-openapi.yml
- filename: websearch-mcp-com-web-api-openapi.yml
  format: yaml
  label: Web Search MCP Web API
  slug: websearch-mcp-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websearch-mcp-com/openapi/websearch-mcp-com-web-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: websearch-mcp.com
  spf: true
hosts:
- cert_expires: Mar  4 01:07:30 2027 GMT
  host: websearch-mcp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Web Search MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Web Search MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Web Search MCP
provider_slug: websearch-mcp-com
slug: websearch-mcp-com-domain-security
source_filename: websearch-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: websearch-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:07:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: websearch-mcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/websearch-mcp-com/security/websearch-mcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web Search
- AI Tools
- Search Results
---
