---
api_specs:
- filename: entergram-accounts-api-openapi.yml
  format: yaml
  label: Entergram Accounts API
  slug: entergram-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-accounts-api-openapi.yml
- filename: entergram-chat-commands-api-openapi.yml
  format: yaml
  label: Entergram Chat Commands API
  slug: entergram-chat-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-chat-commands-api-openapi.yml
- filename: entergram-chats-api-openapi.yml
  format: yaml
  label: Entergram Chats API
  slug: entergram-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-chats-api-openapi.yml
- filename: entergram-contacts-api-openapi.yml
  format: yaml
  label: Entergram Contacts API
  slug: entergram-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-contacts-api-openapi.yml
- filename: entergram-custom-fields-api-openapi.yml
  format: yaml
  label: Entergram Custom Fields API
  slug: entergram-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-custom-fields-api-openapi.yml
- filename: entergram-events-api-openapi.yml
  format: yaml
  label: Entergram Events API
  slug: entergram-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-events-api-openapi.yml
- filename: entergram-groups-api-openapi.yml
  format: yaml
  label: Entergram Groups API
  slug: entergram-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-groups-api-openapi.yml
- filename: entergram-live-chats-api-openapi.yml
  format: yaml
  label: Entergram Live Chats API
  slug: entergram-live-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-live-chats-api-openapi.yml
- filename: entergram-make-webhooks-api-openapi.yml
  format: yaml
  label: Entergram Make webhooks API
  slug: entergram-make-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-make-webhooks-api-openapi.yml
- filename: entergram-members-api-openapi.yml
  format: yaml
  label: Entergram Members API
  slug: entergram-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-members-api-openapi.yml
- filename: entergram-messages-api-openapi.yml
  format: yaml
  label: Entergram Messages API
  slug: entergram-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-messages-api-openapi.yml
- filename: entergram-system-api-openapi.yml
  format: yaml
  label: Entergram System API
  slug: entergram-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-system-api-openapi.yml
- filename: entergram-tickets-api-openapi.yml
  format: yaml
  label: Entergram Tickets API
  slug: entergram-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-tickets-api-openapi.yml
- filename: entergram-webhooks-api-openapi.yml
  format: yaml
  label: Entergram Webhooks API
  slug: entergram-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-webhooks-api-openapi.yml
- filename: entergram-workspace-api-openapi.yml
  format: yaml
  label: Entergram Workspace API
  slug: entergram-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-workspace-api-openapi.yml
- filename: entergram-workspace-chats-api-openapi.yml
  format: yaml
  label: Entergram Workspace Chats API
  slug: entergram-workspace-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entergram/openapi/entergram-workspace-chats-api-openapi.yml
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
  dnssec_validated: false
  domain: entergram.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - stripe
hosts:
- cert_expires: Feb 28 17:40:55 2027 GMT
  host: www.entergram.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 17:40:55 2027 GMT
  host: api.entergram.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Entergram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Entergram, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Entergram
provider_slug: entergram
slug: entergram-domain-security
source_filename: entergram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.entergram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:40:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.entergram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:40:55 2027 GMT\n  hsts: null\ndomains:\n- domain: entergram.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entergram/security/entergram-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Messaging
- Notification
- Communications
- CRM
- Telegram
- Customer Service
- Ticketing
- Sales
- MCP
- Webhook
---
