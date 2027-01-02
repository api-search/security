---
api_specs:
- filename: messengeragent-dev-account-setup-api-openapi.yml
  format: yaml
  label: Agent Messenger Account setup API
  slug: messengeragent-dev-account-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-account-setup-api-openapi.yml
- filename: messengeragent-dev-accounts-api-openapi.yml
  format: yaml
  label: Agent Messenger Accounts API
  slug: messengeragent-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-accounts-api-openapi.yml
- filename: messengeragent-dev-contacts-api-openapi.yml
  format: yaml
  label: Agent Messenger Contacts API
  slug: messengeragent-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-contacts-api-openapi.yml
- filename: messengeragent-dev-conversations-api-openapi.yml
  format: yaml
  label: Agent Messenger Conversations API
  slug: messengeragent-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-conversations-api-openapi.yml
- filename: messengeragent-dev-embedding-api-openapi.yml
  format: yaml
  label: Agent Messenger Embedding API
  slug: messengeragent-dev-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-embedding-api-openapi.yml
- filename: messengeragent-dev-messages-api-openapi.yml
  format: yaml
  label: Agent Messenger Messages API
  slug: messengeragent-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-messages-api-openapi.yml
- filename: messengeragent-dev-webhooks-api-openapi.yml
  format: yaml
  label: Agent Messenger Webhooks API
  slug: messengeragent-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: messengeragent.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 16 03:59:17 2027 GMT
  host: messengeragent.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Messenger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Messenger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agent Messenger
provider_slug: messengeragent-dev
slug: messengeragent-dev-domain-security
source_filename: messengeragent-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: messengeragent.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:59:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: messengeragent.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/messengeragent-dev/security/messengeragent-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Messaging
- WhatsApp
- Telegram
- LinkedIn
- Facebook Messenger
- MCP
- AI Agents
- Chat
---
