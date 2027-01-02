---
api_specs:
- filename: threads-mcp-app-authorization-api-openapi.yml
  format: yaml
  label: Threads MCP Authorization API
  slug: threads-mcp-app-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-authorization-api-openapi.yml
- filename: threads-mcp-app-discovery-api-openapi.yml
  format: yaml
  label: Threads MCP Discovery API
  slug: threads-mcp-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-discovery-api-openapi.yml
- filename: threads-mcp-app-mcp-api-openapi.yml
  format: yaml
  label: Threads MCP MCP API
  slug: threads-mcp-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: threads-mcp.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 23:05:41 2027 GMT
  host: threads-mcp.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Threads MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Threads MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Threads MCP
provider_slug: threads-mcp-app
slug: threads-mcp-app-domain-security
source_filename: threads-mcp-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: threads-mcp.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:05:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: threads-mcp.app\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threads-mcp-app/security/threads-mcp-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Threads
- MCP
- Artificial Intelligence
- Connector
---
