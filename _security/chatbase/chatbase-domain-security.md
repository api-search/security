---
api_specs:
- filename: chatbase-chat-api-openapi.yml
  format: yaml
  label: Chatbase Chat API
  slug: chatbase-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbase/openapi/chatbase-chat-api-openapi.yml
- filename: chatbase-chatbots-api-openapi.yml
  format: yaml
  label: Chatbase Chatbots API
  slug: chatbase-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbase/openapi/chatbase-chatbots-api-openapi.yml
- filename: chatbase-contacts-api-openapi.yml
  format: yaml
  label: Chatbase Contacts API
  slug: chatbase-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbase/openapi/chatbase-contacts-api-openapi.yml
- filename: chatbase-conversations-api-openapi.yml
  format: yaml
  label: Chatbase Conversations API
  slug: chatbase-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbase/openapi/chatbase-conversations-api-openapi.yml
- filename: chatbase-leads-api-openapi.yml
  format: yaml
  label: Chatbase Leads API
  slug: chatbase-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbase/openapi/chatbase-leads-api-openapi.yml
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
  domain: chatbase.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 20 18:15:16 2027 GMT
  host: www.chatbase.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chatbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chatbase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chatbase
provider_slug: chatbase
slug: chatbase-domain-security
source_filename: chatbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chatbase.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:15:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chatbase.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatbase/security/chatbase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Chatbots
- AI Agents
- Customer Service
- Conversational AI
---
