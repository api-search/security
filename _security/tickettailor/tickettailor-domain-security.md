---
api_specs:
- filename: tickettailor-check-ins-api-openapi.yml
  format: yaml
  label: Ticket Tailor Check-ins API
  slug: tickettailor-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-check-ins-api-openapi.yml
- filename: tickettailor-event-series-api-openapi.yml
  format: yaml
  label: Ticket Tailor Event Series API
  slug: tickettailor-event-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-event-series-api-openapi.yml
- filename: tickettailor-events-api-openapi.yml
  format: yaml
  label: Ticket Tailor Events API
  slug: tickettailor-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-events-api-openapi.yml
- filename: tickettailor-issued-tickets-api-openapi.yml
  format: yaml
  label: Ticket Tailor Issued Tickets API
  slug: tickettailor-issued-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-issued-tickets-api-openapi.yml
- filename: tickettailor-orders-api-openapi.yml
  format: yaml
  label: Ticket Tailor Orders API
  slug: tickettailor-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-orders-api-openapi.yml
- filename: tickettailor-ticket-types-api-openapi.yml
  format: yaml
  label: Ticket Tailor Ticket Types API
  slug: tickettailor-ticket-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-ticket-types-api-openapi.yml
- filename: tickettailor-utility-api-openapi.yml
  format: yaml
  label: Ticket Tailor Utility API
  slug: tickettailor-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-utility-api-openapi.yml
- filename: tickettailor-vouchers-api-openapi.yml
  format: yaml
  label: Ticket Tailor Vouchers API
  slug: tickettailor-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickettailor/openapi/tickettailor-vouchers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tickettailor.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - facebook
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Mar  4 22:36:39 2027 GMT
  host: www.tickettailor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 01:15:45 2027 GMT
  host: developers.tickettailor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:36:39 2027 GMT
  host: api.tickettailor.com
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
name: Ticket Tailor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ticket Tailor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ticket Tailor
provider_slug: tickettailor
slug: tickettailor-domain-security
source_filename: tickettailor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tickettailor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:36:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.tickettailor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:15:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tickettailor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:36:39 2027 GMT\n  hsts: null\ndomains:\n- domain: tickettailor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - ahrefs\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - hubspot\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickettailor/security/tickettailor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event Ticketing
- Event
- Ticketing
- Box Office
- Payments
- Registration
---
