---
api_specs:
- filename: sendoso-marketplace-api-openapi.yml
  format: yaml
  label: Sendoso Marketplace and SmartSend API
  slug: sendoso-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-marketplace-api-openapi.yml
- filename: sendoso-webhooks-asyncapi.yml
  format: yaml
  label: Sendoso Webhooks
  slug: sendoso-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sendoso/asyncapi/sendoso-webhooks-asyncapi.yml
- filename: sendoso-campaigns-api-openapi.yml
  format: yaml
  label: Sendoso Campaigns API
  slug: sendoso-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-campaigns-api-openapi.yml
- filename: sendoso-sends-api-openapi.yml
  format: yaml
  label: Sendoso Sends API
  slug: sendoso-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-sends-api-openapi.yml
- filename: sendoso-smartsend-api-openapi.yml
  format: yaml
  label: Sendoso Smart Send API
  slug: sendoso-smartsend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-smartsend-api-openapi.yml
- filename: sendoso-teams-api-openapi.yml
  format: yaml
  label: Sendoso Teams API
  slug: sendoso-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-teams-api-openapi.yml
- filename: sendoso-users-api-openapi.yml
  format: yaml
  label: Sendoso Users API
  slug: sendoso-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-users-api-openapi.yml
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
  domain: sendoso.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - notion
  - stripe
hosts:
- cert_expires: Jan 24 23:13:25 2027 GMT
  host: www.sendoso.com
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
- cert_expires: Feb 13 00:26:28 2027 GMT
  host: developer.sendoso.com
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
- cert_expires: May 25 07:55:52 2027 GMT
  host: app.sendoso.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sendoso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendoso, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sendoso
provider_slug: sendoso
slug: sendoso-domain-security
source_filename: sendoso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sendoso.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:13:25 2027 GMT\n  hsts: false\n- host: developer.sendoso.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:26:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.sendoso.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 07:55:52 2027 GMT\n  hsts: null\ndomains:\n- domain: sendoso.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - notion\n\
  \  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendoso/security/sendoso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Corporate Gifting
- Direct Mail
- Sales Engagement
- Marketing Automation
- CRM Integration
- E Gifts
- Swag and Merchandise
- Fulfillment
- Employee Recognition
- Account Based Marketing
- SCIM Provisioning
- Webhook
- A2A
- Gifting
- B2B
- Sales Enablement
- Artificial Intelligence
- Personalization
---
