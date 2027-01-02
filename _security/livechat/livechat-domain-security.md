---
api_specs:
- filename: livechat-asyncapi.yml
  format: yaml
  label: LiveChat Webhooks and RTM API
  slug: webhooks-and-rtm
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/livechat/refs/heads/main/openapi/livechat-asyncapi.yml
- filename: livechat-chats-api-openapi.yml
  format: yaml
  label: LiveChat Chats API
  slug: livechat-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-chats-api-openapi.yml
- filename: livechat-customers-api-openapi.yml
  format: yaml
  label: LiveChat Customers API
  slug: livechat-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-customers-api-openapi.yml
- filename: livechat-events-api-openapi.yml
  format: yaml
  label: LiveChat Events API
  slug: livechat-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-events-api-openapi.yml
- filename: livechat-other-api-openapi.yml
  format: yaml
  label: LiveChat Other API
  slug: livechat-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-other-api-openapi.yml
- filename: livechat-properties-api-openapi.yml
  format: yaml
  label: LiveChat Properties API
  slug: livechat-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-properties-api-openapi.yml
- filename: livechat-status-api-openapi.yml
  format: yaml
  label: LiveChat Status API
  slug: livechat-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-status-api-openapi.yml
- filename: livechat-threads-api-openapi.yml
  format: yaml
  label: LiveChat Threads API
  slug: livechat-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livechat/openapi/livechat-threads-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: livechat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: text.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - miro
  - openai
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: www.livechat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: platform.text.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: api.livechatinc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LiveChat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LiveChat, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LiveChat
provider_slug: livechat
slug: livechat-domain-security
source_filename: livechat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.livechat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.text.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.livechatinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: livechat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: text.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livechat/security/livechat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Chat
- Customer Service
- Messaging
- Sales
- Help Desk
---
