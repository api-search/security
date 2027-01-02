---
api_specs:
- filename: tickets-dev-capture-api-openapi.yml
  format: yaml
  label: Tickets.dev Capture API
  slug: tickets-dev-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-capture-api-openapi.yml
- filename: tickets-dev-events-api-openapi.yml
  format: yaml
  label: Tickets.dev Events API
  slug: tickets-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-events-api-openapi.yml
- filename: tickets-dev-health-api-openapi.yml
  format: yaml
  label: Tickets.dev Health API
  slug: tickets-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tickets.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  3 11:42:10 2027 GMT
  host: tickets.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 11:32:42 2027 GMT
  host: api.tickets.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tickets.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tickets.dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tickets.dev
provider_slug: tickets-dev
slug: tickets-dev-domain-security
source_filename: tickets-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickets.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:42:10 2027 GMT\n  hsts: false\n- host: api.tickets.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:32:42 2027 GMT\n  hsts: null\ndomains:\n- domain: tickets.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickets-dev/security/tickets-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Ticketing
- Market Data
- Pricing
- Inventory
- Seat Maps
- Resale
- Event
---
