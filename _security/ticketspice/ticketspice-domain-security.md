---
api_specs:
- filename: ticketspice-coupons-api-openapi.yml
  format: yaml
  label: TicketSpice Coupons API
  slug: ticketspice-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-coupons-api-openapi.yml
- filename: ticketspice-customers-api-openapi.yml
  format: yaml
  label: TicketSpice Customers API
  slug: ticketspice-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-customers-api-openapi.yml
- filename: ticketspice-forms-api-openapi.yml
  format: yaml
  label: TicketSpice Forms API
  slug: ticketspice-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-forms-api-openapi.yml
- filename: ticketspice-health-api-openapi.yml
  format: yaml
  label: TicketSpice Health API
  slug: ticketspice-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-health-api-openapi.yml
- filename: ticketspice-orders-api-openapi.yml
  format: yaml
  label: TicketSpice Orders API
  slug: ticketspice-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-orders-api-openapi.yml
- filename: ticketspice-registrants-api-openapi.yml
  format: yaml
  label: TicketSpice Registrants API
  slug: ticketspice-registrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-registrants-api-openapi.yml
- filename: ticketspice-subscriptions-api-openapi.yml
  format: yaml
  label: TicketSpice Subscriptions API
  slug: ticketspice-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-subscriptions-api-openapi.yml
- filename: ticketspice-tickets-api-openapi.yml
  format: yaml
  label: TicketSpice Tickets API
  slug: ticketspice-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-tickets-api-openapi.yml
- filename: ticketspice-transactions-api-openapi.yml
  format: yaml
  label: TicketSpice Transactions API
  slug: ticketspice-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-transactions-api-openapi.yml
- filename: ticketspice-webhooks-api-openapi.yml
  format: yaml
  label: TicketSpice Webhooks API
  slug: ticketspice-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketspice/openapi/ticketspice-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:security@webconnex.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ticketspice.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webconnex.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.ticketspice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 13:39:16 2027 GMT
  host: docs.webconnex.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 11:32:07 2027 GMT
  host: api.webconnex.com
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
name: TicketSpice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TicketSpice, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TicketSpice
provider_slug: ticketspice
slug: ticketspice-domain-security
source_filename: ticketspice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ticketspice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.webconnex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 13:39:16 2027 GMT\n  hsts: false\n- host: api.webconnex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:32:07 2027 GMT\n  hsts: null\ndomains:\n- domain: ticketspice.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:security@webconnex.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: webconnex.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticketspice/security/ticketspice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event Ticketing
- Ticketing
- Event
- Registration
- Payments
- Webconnex
---
