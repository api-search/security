---
api_specs:
- filename: intercom-admins-api-openapi.yml
  format: yaml
  label: Intercom Admins API
  slug: intercom-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-admins-api-openapi.yml
- filename: intercom-articles-api-openapi.yml
  format: yaml
  label: Intercom Articles API
  slug: intercom-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-articles-api-openapi.yml
- filename: intercom-companies-api-openapi.yml
  format: yaml
  label: Intercom Companies API
  slug: intercom-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-companies-api-openapi.yml
- filename: intercom-contacts-api-openapi.yml
  format: yaml
  label: Intercom Contacts API
  slug: intercom-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-contacts-api-openapi.yml
- filename: intercom-conversations-api-openapi.yml
  format: yaml
  label: Intercom Conversations API
  slug: intercom-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-conversations-api-openapi.yml
- filename: intercom-data-events-api-openapi.yml
  format: yaml
  label: Intercom Data Events API
  slug: intercom-data-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-data-events-api-openapi.yml
- filename: intercom-messages-api-openapi.yml
  format: yaml
  label: Intercom Messages API
  slug: intercom-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-messages-api-openapi.yml
- filename: intercom-news-api-openapi.yml
  format: yaml
  label: Intercom News API
  slug: intercom-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-news-api-openapi.yml
- filename: intercom-segments-api-openapi.yml
  format: yaml
  label: Intercom Segments API
  slug: intercom-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intercom/openapi/intercom-segments-api-openapi.yml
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
  domain: intercom.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - facebook
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: intercom.io
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  5 13:04:42 2027 GMT
  host: developers.intercom.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:35:26 2027 GMT
  host: www.intercom.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.intercom.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Intercom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intercom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Intercom
provider_slug: intercom
slug: intercom-domain-security
source_filename: intercom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.intercom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:04:42 2027 GMT\n  hsts: false\n- host: www.intercom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:35:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.intercom.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: intercom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: intercom.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intercom/security/intercom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Service
- Messaging
- Conversational AI
- Help Desk
- Chatbots
---
