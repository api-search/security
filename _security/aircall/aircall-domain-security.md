---
api_specs:
- filename: aircall-calls-api-openapi.yml
  format: yaml
  label: Aircall Calls API
  slug: aircall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-calls-api-openapi.yml
- filename: aircall-numbers-api-openapi.yml
  format: yaml
  label: Aircall Numbers API
  slug: aircall-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-numbers-api-openapi.yml
- filename: aircall-contacts-api-openapi.yml
  format: yaml
  label: Aircall Contacts API
  slug: aircall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-contacts-api-openapi.yml
- filename: aircall-webhooks-asyncapi.yml
  format: yaml
  label: Aircall Webhooks API
  slug: aircall-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aircall/asyncapi/aircall-webhooks-asyncapi.yml
- filename: aircall-conversation-intelligence-api-openapi.yml
  format: yaml
  label: Aircall Conversation Intelligence API
  slug: aircall-conversation-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-conversation-intelligence-api-openapi.yml
- filename: aircall-calls-api-openapi.yml
  format: yaml
  label: Aircall Calls API
  slug: aircall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-calls-api-openapi.yml
- filename: aircall-contacts-api-openapi.yml
  format: yaml
  label: Aircall Contacts API
  slug: aircall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-contacts-api-openapi.yml
- filename: aircall-conversation-intelligence-api-openapi.yml
  format: yaml
  label: Aircall Conversation Intelligence API
  slug: aircall-conversation-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-conversation-intelligence-api-openapi.yml
- filename: aircall-numbers-api-openapi.yml
  format: yaml
  label: Aircall Numbers API
  slug: aircall-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-numbers-api-openapi.yml
- filename: aircall-tags-api-openapi.yml
  format: yaml
  label: Aircall Tags API
  slug: aircall-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-tags-api-openapi.yml
- filename: aircall-teams-api-openapi.yml
  format: yaml
  label: Aircall Teams API
  slug: aircall-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-teams-api-openapi.yml
- filename: aircall-users-api-openapi.yml
  format: yaml
  label: Aircall Users API
  slug: aircall-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-users-api-openapi.yml
- filename: aircall-webhooks-api-openapi.yml
  format: yaml
  label: Aircall Webhooks API
  slug: aircall-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircall/openapi/aircall-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aircall.io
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
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Jan 20 23:15:06 2027 GMT
  host: aircall.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 06:43:27 2027 GMT
  host: developer.aircall.io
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.aircall.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aircall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aircall, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aircall
provider_slug: aircall
slug: aircall-domain-security
source_filename: aircall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aircall.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:15:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.aircall.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:43:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aircall.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aircall.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n \
  \ - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aircall/security/aircall-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- Voice
- Cloud Phone
- CRM
- Sales
---
