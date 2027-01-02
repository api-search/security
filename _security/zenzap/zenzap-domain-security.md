---
api_specs:
- filename: zenzap-agentic-api-openapi.yml
  format: yaml
  label: ZenZap Agentic API
  slug: zenzap-agentic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-agentic-api-openapi.yml
- filename: zenzap-long-polling-api-openapi.yml
  format: yaml
  label: ZenZap Long Polling API
  slug: zenzap-long-polling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-long-polling-api-openapi.yml
- filename: zenzap-members-api-openapi.yml
  format: yaml
  label: ZenZap Members API
  slug: zenzap-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-members-api-openapi.yml
- filename: zenzap-messages-api-openapi.yml
  format: yaml
  label: ZenZap Messages API
  slug: zenzap-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-messages-api-openapi.yml
- filename: zenzap-polls-api-openapi.yml
  format: yaml
  label: ZenZap Polls API
  slug: zenzap-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-polls-api-openapi.yml
- filename: zenzap-tasks-api-openapi.yml
  format: yaml
  label: ZenZap Tasks API
  slug: zenzap-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-tasks-api-openapi.yml
- filename: zenzap-topics-group-chats-channels-conversations-api-openapi.yml
  format: yaml
  label: ZenZap Topics (group chats/channels/conversations) API
  slug: zenzap-topics-group-chats-channels-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-topics-group-chats-channels-conversations-api-openapi.yml
- filename: zenzap-oauth-api-openapi.yml
  format: yaml
  label: ZenZap O Auth API
  slug: zenzap-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenzap/openapi/zenzap-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zenzap.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
  - twilio
hosts:
- cert_expires: Feb 24 14:11:17 2027 GMT
  host: www.zenzap.co
  hsts: false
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
- cert_expires: Mar 15 19:59:48 2027 GMT
  host: docs.zenzap.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 04:00:51 2027 GMT
  host: api.zenzap.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZenZap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenZap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ZenZap
provider_slug: zenzap
slug: zenzap-domain-security
source_filename: zenzap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zenzap.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:11:17 2027 GMT\n  hsts: false\n- host: docs.zenzap.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zenzap.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 04:00:51 2027 GMT\n  hsts: null\ndomains:\n- domain: zenzap.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenzap/security/zenzap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Messaging
- Team Communication
- Collaboration
- Chat
- Bots
- Webhook
- Productivity
- Task
---
