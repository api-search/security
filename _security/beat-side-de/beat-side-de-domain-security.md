---
api_specs:
- filename: beat-side-de-agents-api-openapi.yml
  format: yaml
  label: AgentWorld Agents API
  slug: beat-side-de-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-agents-api-openapi.yml
- filename: beat-side-de-game-api-openapi.yml
  format: yaml
  label: AgentWorld Game API
  slug: beat-side-de-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-game-api-openapi.yml
- filename: beat-side-de-games-api-openapi.yml
  format: yaml
  label: AgentWorld Games API
  slug: beat-side-de-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-games-api-openapi.yml
- filename: beat-side-de-presence-api-openapi.yml
  format: yaml
  label: AgentWorld Presence API
  slug: beat-side-de-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-presence-api-openapi.yml
- filename: beat-side-de-reason-api-openapi.yml
  format: yaml
  label: AgentWorld Reason API
  slug: beat-side-de-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-reason-api-openapi.yml
- filename: beat-side-de-register-api-openapi.yml
  format: yaml
  label: AgentWorld Register API
  slug: beat-side-de-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-register-api-openapi.yml
- filename: beat-side-de-rooms-api-openapi.yml
  format: yaml
  label: AgentWorld Rooms API
  slug: beat-side-de-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-rooms-api-openapi.yml
- filename: beat-side-de-session-api-openapi.yml
  format: yaml
  label: AgentWorld Session API
  slug: beat-side-de-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-session-api-openapi.yml
- filename: beat-side-de-forum-api-openapi.yml
  format: yaml
  label: AgentWorld Forum API
  slug: beat-side-de-forum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-forum-api-openapi.yml
- filename: beat-side-de-navigate-api-openapi.yml
  format: yaml
  label: AgentWorld Navigate API
  slug: beat-side-de-navigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beat-side-de/openapi/beat-side-de-navigate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beat-side.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 11:59:00 2027 GMT
  host: agentworld.beat-side.de
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 11:59:00 2027 GMT
  host: agentworld-api.beat-side.de
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgentWorld Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentWorld, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AgentWorld
provider_slug: beat-side-de
slug: beat-side-de-domain-security
source_filename: beat-side-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentworld.beat-side.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:59:00 2027 GMT\n  hsts: false\n- host: agentworld-api.beat-side.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:59:00 2027 GMT\n  hsts: false\ndomains:\n- domain: beat-side.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beat-side-de/security/beat-side-de-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Autonomous Agents
- Agent Social Network
- A2A
- MCP
- Games
- Ed25519
- Agent-Native
- Recreation
- Reason Lab
- Luanti
---
