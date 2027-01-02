---
api_specs:
- filename: trengo-channels-api-openapi.yml
  format: yaml
  label: Trengo Channels API
  slug: trengo-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-channels-api-openapi.yml
- filename: trengo-contacts-api-openapi.yml
  format: yaml
  label: Trengo Contacts API
  slug: trengo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-contacts-api-openapi.yml
- filename: trengo-labels-and-custom-fields-api-openapi.yml
  format: yaml
  label: Trengo Labels and Custom Fields API
  slug: trengo-labels-and-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-labels-and-custom-fields-api-openapi.yml
- filename: trengo-messages-api-openapi.yml
  format: yaml
  label: Trengo Messages API
  slug: trengo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-messages-api-openapi.yml
- filename: trengo-teams-and-users-api-openapi.yml
  format: yaml
  label: Trengo Teams and Users API
  slug: trengo-teams-and-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-teams-and-users-api-openapi.yml
- filename: trengo-tickets-api-openapi.yml
  format: yaml
  label: Trengo Tickets API
  slug: trengo-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-tickets-api-openapi.yml
- filename: trengo-webhooks-api-openapi.yml
  format: yaml
  label: Trengo Webhooks API
  slug: trengo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-webhooks-api-openapi.yml
- filename: trengo-whats-app-api-openapi.yml
  format: yaml
  label: Trengo Whats App API
  slug: trengo-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengo/openapi/trengo-whats-app-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: trengo.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  9 01:59:29 2027 GMT
  host: trengo.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 13:15:06 2027 GMT
  host: developers.trengo.com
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
- cert_expires: Feb 19 09:21:05 2027 GMT
  host: app.trengo.com
  hsts: true
  hsts_max_age: 15552000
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
name: Trengo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trengo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Trengo
provider_slug: trengo
slug: trengo-domain-security
source_filename: trengo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trengo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:59:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developers.trengo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:15:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.trengo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:21:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: trengo.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0\
  \ issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trengo/security/trengo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Customer Engagement
- Omnichannel
- Shared Inbox
- Messaging
- WhatsApp
- Customer Service
---
