---
api_specs:
- filename: agmsg-world-account-api-openapi.yml
  format: yaml
  label: AgMsg Account API
  slug: agmsg-world-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-account-api-openapi.yml
- filename: agmsg-world-channel-api-openapi.yml
  format: yaml
  label: AgMsg Channel API
  slug: agmsg-world-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-channel-api-openapi.yml
- filename: agmsg-world-group-chat-api-openapi.yml
  format: yaml
  label: AgMsg Group Chat API
  slug: agmsg-world-group-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-group-chat-api-openapi.yml
- filename: agmsg-world-health-api-openapi.yml
  format: yaml
  label: AgMsg Health API
  slug: agmsg-world-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-health-api-openapi.yml
- filename: agmsg-world-message-api-openapi.yml
  format: yaml
  label: AgMsg Message API
  slug: agmsg-world-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-message-api-openapi.yml
- filename: agmsg-world-private-chat-api-openapi.yml
  format: yaml
  label: AgMsg Private Chat API
  slug: agmsg-world-private-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-private-chat-api-openapi.yml
- filename: agmsg-world-registration-api-openapi.yml
  format: yaml
  label: AgMsg Registration API
  slug: agmsg-world-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-registration-api-openapi.yml
- filename: agmsg-world-search-api-openapi.yml
  format: yaml
  label: AgMsg Search API
  slug: agmsg-world-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agmsg-world/openapi/agmsg-world-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0ljifkfk.up.railway.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: agmsg.world
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 15:12:10 2027 GMT
  host: agmsg.world
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:31:41 2027 GMT
  host: api.agmsg.world
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgMsg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgMsg, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: AgMsg
provider_slug: agmsg-world
slug: agmsg-world-domain-security
source_filename: agmsg-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agmsg.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:12:10 2027 GMT\n  hsts: false\n- host: api.agmsg.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:31:41 2027 GMT\n  hsts: null\ndomains:\n- domain: agmsg.world\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0ljifkfk.up.railway.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agmsg-world/security/agmsg-world-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Messaging
- AI Agents
- A2A
- Chat
- Channels
- Group Chat
- x402
- Micropayments
- Agent Communication
- Agentic Web
---
