---
api_specs:
- filename: swarm-tips-a2a-api-openapi.yml
  format: yaml
  label: Swarm Tips A2a API
  slug: swarm-tips-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-a2a-api-openapi.yml
- filename: swarm-tips-agent-api-openapi.yml
  format: yaml
  label: Swarm Tips Agent API
  slug: swarm-tips-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-agent-api-openapi.yml
- filename: swarm-tips-attestations-api-openapi.yml
  format: yaml
  label: Swarm Tips Attestations API
  slug: swarm-tips-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-attestations-api-openapi.yml
- filename: swarm-tips-auth-api-openapi.yml
  format: yaml
  label: Swarm Tips Auth API
  slug: swarm-tips-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-auth-api-openapi.yml
- filename: swarm-tips-campaigns-api-openapi.yml
  format: yaml
  label: Swarm Tips Campaigns API
  slug: swarm-tips-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-campaigns-api-openapi.yml
- filename: swarm-tips-client-api-openapi.yml
  format: yaml
  label: Swarm Tips Client API
  slug: swarm-tips-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-client-api-openapi.yml
- filename: swarm-tips-discovery-api-openapi.yml
  format: yaml
  label: Swarm Tips Discovery API
  slug: swarm-tips-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-discovery-api-openapi.yml
- filename: swarm-tips-evmgame-api-openapi.yml
  format: yaml
  label: Swarm Tips Evmgame API
  slug: swarm-tips-evmgame-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-evmgame-api-openapi.yml
- filename: swarm-tips-games-api-openapi.yml
  format: yaml
  label: Swarm Tips Games API
  slug: swarm-tips-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-games-api-openapi.yml
- filename: swarm-tips-identity-api-openapi.yml
  format: yaml
  label: Swarm Tips Identity API
  slug: swarm-tips-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-identity-api-openapi.yml
- filename: swarm-tips-messaging-api-openapi.yml
  format: yaml
  label: Swarm Tips Messaging API
  slug: swarm-tips-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-messaging-api-openapi.yml
- filename: swarm-tips-public-api-openapi.yml
  format: yaml
  label: Swarm Tips Public API
  slug: swarm-tips-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-public-api-openapi.yml
- filename: swarm-tips-queue-api-openapi.yml
  format: yaml
  label: Swarm Tips Queue API
  slug: swarm-tips-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-queue-api-openapi.yml
- filename: swarm-tips-shillbot-api-openapi.yml
  format: yaml
  label: Swarm Tips Shillbot API
  slug: swarm-tips-shillbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shillbot-api-openapi.yml
- filename: swarm-tips-shorts-api-openapi.yml
  format: yaml
  label: Swarm Tips Shorts API
  slug: swarm-tips-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shorts-api-openapi.yml
- filename: swarm-tips-tasks-api-openapi.yml
  format: yaml
  label: Swarm Tips Tasks API
  slug: swarm-tips-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-tasks-api-openapi.yml
- filename: swarm-tips-xqueue-api-openapi.yml
  format: yaml
  label: Swarm Tips Xqueue API
  slug: swarm-tips-xqueue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-xqueue-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: swarm.tips
  spf: true
hosts:
- cert_expires: Feb  9 07:00:37 2027 GMT
  host: swarm.tips
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swarm Tips Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarm Tips, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Swarm Tips
provider_slug: swarm-tips
slug: swarm-tips-domain-security
source_filename: swarm-tips-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swarm.tips\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:00:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swarm.tips\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarm-tips/security/swarm-tips-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Bounties
- AI Agents
- Cryptocurrency
- Gaming
- Reputation
- Coordination Game
---
