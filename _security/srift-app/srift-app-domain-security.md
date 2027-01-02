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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: srift.app
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 13 18:07:37 2027 GMT
  host: srift.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SRIFT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SRIFT, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SRIFT
provider_slug: srift-app
slug: srift-app-domain-security
source_filename: srift-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: srift.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 18:07:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: srift.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
