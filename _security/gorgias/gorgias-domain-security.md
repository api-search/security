---
api_specs:
- filename: gorgias-asyncapi.yml
  format: yaml
  label: Gorgias Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/gorgias/refs/heads/main/asyncapi/gorgias-asyncapi.yml
- filename: gorgias-account-api-openapi.yml
  format: yaml
  label: Gorgias Account API
  slug: gorgias-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-account-api-openapi.yml
- filename: gorgias-customers-api-openapi.yml
  format: yaml
  label: Gorgias Customers API
  slug: gorgias-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-customers-api-openapi.yml
- filename: gorgias-integrations-api-openapi.yml
  format: yaml
  label: Gorgias Integrations API
  slug: gorgias-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-integrations-api-openapi.yml
- filename: gorgias-macros-api-openapi.yml
  format: yaml
  label: Gorgias Macros API
  slug: gorgias-macros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-macros-api-openapi.yml
- filename: gorgias-messages-api-openapi.yml
  format: yaml
  label: Gorgias Messages API
  slug: gorgias-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-messages-api-openapi.yml
- filename: gorgias-rules-api-openapi.yml
  format: yaml
  label: Gorgias Rules API
  slug: gorgias-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-rules-api-openapi.yml
- filename: gorgias-surveys-api-openapi.yml
  format: yaml
  label: Gorgias Surveys API
  slug: gorgias-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-surveys-api-openapi.yml
- filename: gorgias-tags-api-openapi.yml
  format: yaml
  label: Gorgias Tags API
  slug: gorgias-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-tags-api-openapi.yml
- filename: gorgias-teams-api-openapi.yml
  format: yaml
  label: Gorgias Teams API
  slug: gorgias-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-teams-api-openapi.yml
- filename: gorgias-tickets-api-openapi.yml
  format: yaml
  label: Gorgias Tickets API
  slug: gorgias-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-tickets-api-openapi.yml
- filename: gorgias-users-api-openapi.yml
  format: yaml
  label: Gorgias Users API
  slug: gorgias-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-users-api-openapi.yml
- filename: gorgias-views-api-openapi.yml
  format: yaml
  label: Gorgias Views API
  slug: gorgias-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-views-api-openapi.yml
- filename: gorgias-widgets-api-openapi.yml
  format: yaml
  label: Gorgias Widgets API
  slug: gorgias-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorgias/openapi/gorgias-widgets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gorgias.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 21:32:54 2027 GMT
  host: www.gorgias.com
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
- cert_expires: Mar 13 18:23:11 2027 GMT
  host: developers.gorgias.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gorgias Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gorgias, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gorgias
provider_slug: gorgias
slug: gorgias-domain-security
source_filename: gorgias-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gorgias.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:32:54 2027 GMT\n  hsts: false\n- host: developers.gorgias.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 18:23:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gorgias.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gorgias/security/gorgias-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Service
- Help Desk
- E-Commerce
- Shopify
- Ticketing
- Conversations
---
