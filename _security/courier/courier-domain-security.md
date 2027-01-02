---
api_specs:
- filename: courier-asyncapi.yml
  format: yaml
  label: Courier Inbox Real-Time API
  slug: courier-inbox-real-time-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/courier/asyncapi/courier-asyncapi.yml
- filename: courier-audiences-api-openapi.yml
  format: yaml
  label: Courier Audiences API
  slug: courier-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-audiences-api-openapi.yml
- filename: courier-audit-events-api-openapi.yml
  format: yaml
  label: Courier Audit Events API
  slug: courier-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-audit-events-api-openapi.yml
- filename: courier-authentication-api-openapi.yml
  format: yaml
  label: Courier Authentication API
  slug: courier-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-authentication-api-openapi.yml
- filename: courier-automations-api-openapi.yml
  format: yaml
  label: Courier Automations API
  slug: courier-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-automations-api-openapi.yml
- filename: courier-brands-api-openapi.yml
  format: yaml
  label: Courier Brands API
  slug: courier-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-brands-api-openapi.yml
- filename: courier-bulk-api-openapi.yml
  format: yaml
  label: Courier Bulk API
  slug: courier-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-bulk-api-openapi.yml
- filename: courier-courier-create-api-openapi.yml
  format: yaml
  label: Courier Create API
  slug: courier-courier-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-courier-create-api-openapi.yml
- filename: courier-device-tokens-api-openapi.yml
  format: yaml
  label: Courier Device Tokens API
  slug: courier-device-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-device-tokens-api-openapi.yml
- filename: courier-inbound-api-openapi.yml
  format: yaml
  label: Courier Inbound API
  slug: courier-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-inbound-api-openapi.yml
- filename: courier-journeys-api-openapi.yml
  format: yaml
  label: Courier Journeys API
  slug: courier-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-journeys-api-openapi.yml
- filename: courier-lists-api-openapi.yml
  format: yaml
  label: Courier Lists API
  slug: courier-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-lists-api-openapi.yml
- filename: courier-notification-templates-api-openapi.yml
  format: yaml
  label: Courier Notification Templates API
  slug: courier-notification-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-notification-templates-api-openapi.yml
- filename: courier-providers-api-openapi.yml
  format: yaml
  label: Courier Providers API
  slug: courier-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-providers-api-openapi.yml
- filename: courier-routing-strategies-api-openapi.yml
  format: yaml
  label: Courier Routing Strategies API
  slug: courier-routing-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-routing-strategies-api-openapi.yml
- filename: courier-send-api-openapi.yml
  format: yaml
  label: Courier Send API
  slug: courier-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-send-api-openapi.yml
- filename: courier-sent-messages-api-openapi.yml
  format: yaml
  label: Courier Sent Messages API
  slug: courier-sent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-sent-messages-api-openapi.yml
- filename: courier-tenants-api-openapi.yml
  format: yaml
  label: Courier Tenants API
  slug: courier-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-tenants-api-openapi.yml
- filename: courier-translations-api-openapi.yml
  format: yaml
  label: Courier Translations API
  slug: courier-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-translations-api-openapi.yml
- filename: courier-user-preferences-api-openapi.yml
  format: yaml
  label: Courier User Preferences API
  slug: courier-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-user-preferences-api-openapi.yml
- filename: courier-user-profiles-api-openapi.yml
  format: yaml
  label: Courier User Profiles API
  slug: courier-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-user-profiles-api-openapi.yml
- filename: courier-user-tenants-api-openapi.yml
  format: yaml
  label: Courier User Tenants API
  slug: courier-user-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courier/openapi/courier-user-tenants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: courier.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: courier.io
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 14:38:37 2027 GMT
  host: www.courier.com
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
- cert_expires: Feb  9 23:53:51 2027 GMT
  host: realtime.courier.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 16:36:15 2027 GMT
  host: api.courier.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Courier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Courier, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Courier
provider_slug: courier
slug: courier-domain-security
source_filename: courier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.courier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:38:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: realtime.courier.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:53:51 2027 GMT\n  hsts: null\n- host: api.courier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:36:15 2027 GMT\n  hsts: null\ndomains:\n- domain: courier.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ anthropic\n  - apple\n  - google\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: courier.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/courier/security/courier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Notification
- Email
- SMS
- Push
- Real-Time
---
