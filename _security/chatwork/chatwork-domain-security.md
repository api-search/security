---
api_specs:
- filename: chatwork-contacts-api-openapi.yml
  format: yaml
  label: Chatwork Contacts API
  slug: chatwork-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-contacts-api-openapi.yml
- filename: chatwork-files-api-openapi.yml
  format: yaml
  label: Chatwork Files API
  slug: chatwork-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-files-api-openapi.yml
- filename: chatwork-incoming-requests-api-openapi.yml
  format: yaml
  label: Chatwork Incoming Requests API
  slug: chatwork-incoming-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-incoming-requests-api-openapi.yml
- filename: chatwork-link-api-openapi.yml
  format: yaml
  label: Chatwork Link API
  slug: chatwork-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-link-api-openapi.yml
- filename: chatwork-me-api-openapi.yml
  format: yaml
  label: Chatwork Me API
  slug: chatwork-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-me-api-openapi.yml
- filename: chatwork-members-api-openapi.yml
  format: yaml
  label: Chatwork Members API
  slug: chatwork-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-members-api-openapi.yml
- filename: chatwork-messages-api-openapi.yml
  format: yaml
  label: Chatwork Messages API
  slug: chatwork-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-messages-api-openapi.yml
- filename: chatwork-rooms-api-openapi.yml
  format: yaml
  label: Chatwork Rooms API
  slug: chatwork-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-rooms-api-openapi.yml
- filename: chatwork-tasks-api-openapi.yml
  format: yaml
  label: Chatwork Tasks API
  slug: chatwork-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatwork/openapi/chatwork-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: chatwork.com
  spf: true
hosts:
- cert_expires: Jan  3 01:43:23 2027 GMT
  host: go.chatwork.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Jan 30 18:21:14 2027 GMT
  host: developer.chatwork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.chatwork.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chatwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chatwork, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Chatwork
provider_slug: chatwork
slug: chatwork-domain-security
source_filename: chatwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: go.chatwork.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  3 01:43:23 2027 GMT\n  hsts: false\n- host: developer.chatwork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:21:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chatwork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: chatwork.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatwork/security/chatwork-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Messaging
- Chat
- Collaboration
- Productivity
- Task
---
