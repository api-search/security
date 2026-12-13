---
api_specs:
- filename: srift-app-agent-api-openapi.yml
  format: yaml
  label: SRIFT Agent API
  slug: srift-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-agent-api-openapi.yml
- filename: srift-app-chat-api-openapi.yml
  format: yaml
  label: SRIFT Chat API
  slug: srift-app-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-chat-api-openapi.yml
- filename: srift-app-discovery-api-openapi.yml
  format: yaml
  label: SRIFT Discovery API
  slug: srift-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-discovery-api-openapi.yml
- filename: srift-app-mcp-api-openapi.yml
  format: yaml
  label: SRIFT MCP API
  slug: srift-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-mcp-api-openapi.yml
- filename: srift-app-monitor-api-openapi.yml
  format: yaml
  label: SRIFT Monitor API
  slug: srift-app-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-monitor-api-openapi.yml
- filename: srift-app-peerknock-api-openapi.yml
  format: yaml
  label: SRIFT Peerknock API
  slug: srift-app-peerknock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-peerknock-api-openapi.yml
- filename: srift-app-session-api-openapi.yml
  format: yaml
  label: SRIFT Session API
  slug: srift-app-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-session-api-openapi.yml
- filename: srift-app-transfer-api-openapi.yml
  format: yaml
  label: SRIFT Transfer API
  slug: srift-app-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-transfer-api-openapi.yml
- filename: srift-app-transport-api-openapi.yml
  format: yaml
  label: SRIFT Transport API
  slug: srift-app-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-transport-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: srift.app
  spf: true
hosts:
- cert_expires: Jan 19 21:26:50 2027 GMT
  host: srift.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SRIFT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SRIFT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SRIFT
provider_slug: srift-app
slug: srift-app-domain-security
source_filename: srift-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: srift.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:26:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: srift.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/srift-app/security/srift-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- File Transfer
- Peer-to-Peer
- End-to-End Encryption
- Decentralized
- Open Source
- MCP Server
---
