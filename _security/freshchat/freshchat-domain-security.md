---
api_specs:
- filename: freshchat-accounts-api-openapi.yml
  format: yaml
  label: Freshchat Accounts API
  slug: freshchat-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-accounts-api-openapi.yml
- filename: freshchat-agents-api-openapi.yml
  format: yaml
  label: Freshchat Agents API
  slug: freshchat-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-agents-api-openapi.yml
- filename: freshchat-channels-api-openapi.yml
  format: yaml
  label: Freshchat Channels API
  slug: freshchat-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-channels-api-openapi.yml
- filename: freshchat-conversations-api-openapi.yml
  format: yaml
  label: Freshchat Conversations API
  slug: freshchat-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-conversations-api-openapi.yml
- filename: freshchat-csat-api-openapi.yml
  format: yaml
  label: Freshchat CSAT API
  slug: freshchat-csat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-csat-api-openapi.yml
- filename: freshchat-files-api-openapi.yml
  format: yaml
  label: Freshchat Files API
  slug: freshchat-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-files-api-openapi.yml
- filename: freshchat-groups-api-openapi.yml
  format: yaml
  label: Freshchat Groups API
  slug: freshchat-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-groups-api-openapi.yml
- filename: freshchat-messages-api-openapi.yml
  format: yaml
  label: Freshchat Messages API
  slug: freshchat-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-messages-api-openapi.yml
- filename: freshchat-metrics-api-openapi.yml
  format: yaml
  label: Freshchat Metrics API
  slug: freshchat-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-metrics-api-openapi.yml
- filename: freshchat-outboundmessages-api-openapi.yml
  format: yaml
  label: Freshchat OutboundMessages API
  slug: freshchat-outboundmessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-outboundmessages-api-openapi.yml
- filename: freshchat-roles-api-openapi.yml
  format: yaml
  label: Freshchat Roles API
  slug: freshchat-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-roles-api-openapi.yml
- filename: freshchat-users-api-openapi.yml
  format: yaml
  label: Freshchat Users API
  slug: freshchat-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-users-api-openapi.yml
- filename: freshchat-business-hours-api-openapi.yml
  format: yaml
  label: Freshchat Business Hours API
  slug: freshchat-business-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshchat/openapi/freshchat-business-hours-api-openapi.yml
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
  domain: freshworks.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshchat.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 08:48:43 2027 GMT
  host: www.freshworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: developers.freshchat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 14:58:44 2027 GMT
  host: api.freshchat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freshchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freshchat, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Freshchat
provider_slug: freshchat
slug: freshchat-domain-security
source_filename: freshchat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freshworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:48:43 2027 GMT\n  hsts: null\n- host: developers.freshchat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.freshchat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:58:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freshworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: freshchat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshchat/security/freshchat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Messaging
- Live Chat
- Customer Service
- Conversational Engagement
- Omnichannel Messaging
- Chatbots
- Freshworks
---
