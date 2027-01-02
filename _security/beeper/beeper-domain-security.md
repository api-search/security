---
api_specs:
- filename: beeper-accounts-api-openapi.yml
  format: yaml
  label: Beeper Accounts API
  slug: beeper-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-accounts-api-openapi.yml
- filename: beeper-app-api-openapi.yml
  format: yaml
  label: Beeper App API
  slug: beeper-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-app-api-openapi.yml
- filename: beeper-chats-api-openapi.yml
  format: yaml
  label: Beeper Chats API
  slug: beeper-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-chats-api-openapi.yml
- filename: beeper-contacts-api-openapi.yml
  format: yaml
  label: Beeper Contacts API
  slug: beeper-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-contacts-api-openapi.yml
- filename: beeper-files-api-openapi.yml
  format: yaml
  label: Beeper Files API
  slug: beeper-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-files-api-openapi.yml
- filename: beeper-messages-api-openapi.yml
  format: yaml
  label: Beeper Messages API
  slug: beeper-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-messages-api-openapi.yml
- filename: beeper-server-api-openapi.yml
  format: yaml
  label: Beeper Server API
  slug: beeper-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-server-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: beeper.com
  spf: true
hosts:
- cert_expires: Feb  4 17:37:04 2027 GMT
  host: www.beeper.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 20:23:47 2027 GMT
  host: developers.beeper.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Beeper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beeper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Beeper
provider_slug: beeper
slug: beeper-domain-security
source_filename: beeper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.beeper.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:37:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.beeper.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:23:47 2027 GMT\n  hsts: false\ndomains:\n- domain: beeper.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beeper/security/beeper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Messaging
- Chat
- Communications
- Matrix
- MCP
- Desktop
- Aggregator
- Real-Time
---
