---
api_specs:
- filename: manychat-page-api-openapi.yml
  format: yaml
  label: ManyChat Page API
  slug: manychat-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manychat/openapi/manychat-page-api-openapi.yml
- filename: manychat-sending-api-openapi.yml
  format: yaml
  label: ManyChat Sending API
  slug: manychat-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manychat/openapi/manychat-sending-api-openapi.yml
- filename: manychat-subscriber-api-openapi.yml
  format: yaml
  label: ManyChat Subscriber API
  slug: manychat-subscriber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manychat/openapi/manychat-subscriber-api-openapi.yml
- filename: manychat-template-api-openapi.yml
  format: yaml
  label: ManyChat Template API
  slug: manychat-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manychat/openapi/manychat-template-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "usertrust.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manychat.com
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
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb  7 17:45:40 2027 GMT
  host: manychat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: api.manychat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ManyChat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManyChat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ManyChat
provider_slug: manychat
slug: manychat-domain-security
source_filename: manychat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manychat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:45:40 2027 GMT\n  hsts: null\n- host: api.manychat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: manychat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"usertrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manychat/security/manychat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chat Marketing
- Messenger Marketing
- Conversational Commerce
- Marketing Automation
- Instagram
- WhatsApp
- Facebook Messenger
- SMS
- Chatbots
- Customer Engagement
- Automation
---
