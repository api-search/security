---
api_specs:
- filename: nextiva-authentication-api-openapi.yml
  format: yaml
  label: Nextiva Authentication API
  slug: nextiva-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-authentication-api-openapi.yml
- filename: nextiva-call-management-api-openapi.yml
  format: yaml
  label: Nextiva Call Management API
  slug: nextiva-call-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-call-management-api-openapi.yml
- filename: nextiva-campaigns-api-openapi.yml
  format: yaml
  label: Nextiva Campaigns API
  slug: nextiva-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-campaigns-api-openapi.yml
- filename: nextiva-conversations-api-openapi.yml
  format: yaml
  label: Nextiva Conversations API
  slug: nextiva-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-conversations-api-openapi.yml
- filename: nextiva-dtmf-api-openapi.yml
  format: yaml
  label: Nextiva DTMF API
  slug: nextiva-dtmf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-dtmf-api-openapi.yml
- filename: nextiva-email-api-openapi.yml
  format: yaml
  label: Nextiva Email API
  slug: nextiva-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-email-api-openapi.yml
- filename: nextiva-sms-messaging-api-openapi.yml
  format: yaml
  label: Nextiva SMS Messaging API
  slug: nextiva-sms-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-sms-messaging-api-openapi.yml
- filename: nextiva-tickets-api-openapi.yml
  format: yaml
  label: Nextiva Tickets API
  slug: nextiva-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-tickets-api-openapi.yml
- filename: nextiva-transfers-api-openapi.yml
  format: yaml
  label: Nextiva Transfers API
  slug: nextiva-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-transfers-api-openapi.yml
- filename: nextiva-work-items-api-openapi.yml
  format: yaml
  label: Nextiva Work Items API
  slug: nextiva-work-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextiva/openapi/nextiva-work-items-api-openapi.yml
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
  domain: nextiva.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: www.nextiva.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 10:46:53 2027 GMT
  host: developer.nextiva.com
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
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: api.nextiva.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nextiva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextiva, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nextiva
provider_slug: nextiva
slug: nextiva-domain-security
source_filename: nextiva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextiva.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.nextiva.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 10:46:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nextiva.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nextiva.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  -\
  \ postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextiva/security/nextiva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Communications
- Voice
- Contact Center
- Customer Experience
- SMS
- Messaging
- Unified Communications
- VoIP
- Telephony
- Conversational AI
- Call Center
---
