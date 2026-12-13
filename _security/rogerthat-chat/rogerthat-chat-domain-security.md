---
api_specs:
- filename: rogerthat-chat-channels-api-openapi.yml
  format: yaml
  label: Apuchat Channels API
  slug: rogerthat-chat-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-channels-api-openapi.yml
- filename: rogerthat-chat-healthz-api-openapi.yml
  format: yaml
  label: Apuchat Healthz API
  slug: rogerthat-chat-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-healthz-api-openapi.yml
- filename: rogerthat-chat-info-api-openapi.yml
  format: yaml
  label: Apuchat Info API
  slug: rogerthat-chat-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-info-api-openapi.yml
- filename: rogerthat-chat-stats-api-openapi.yml
  format: yaml
  label: Apuchat Stats API
  slug: rogerthat-chat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-stats-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rogerthat.chat
  spf: true
hosts:
- cert_expires: Feb 15 16:25:21 2027 GMT
  host: rogerthat.chat
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apuchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apuchat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apuchat
provider_slug: rogerthat-chat
slug: rogerthat-chat-domain-security
source_filename: rogerthat-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rogerthat.chat\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:25:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rogerthat.chat\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rogerthat-chat/security/rogerthat-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Real-time chat
- Message Bus
- Open Source
- Video Call
---
