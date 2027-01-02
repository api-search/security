---
api_specs:
- filename: blablacar-bus-api-bookings-api-openapi.yml
  format: yaml
  label: BlaBlaCar Bus API Bookings API
  slug: blablacar-bus-api-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blablacar-bus-api/openapi/blablacar-bus-api-bookings-api-openapi.yml
- filename: blablacar-bus-api-routes-api-openapi.yml
  format: yaml
  label: BlaBlaCar Bus API Routes API
  slug: blablacar-bus-api-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blablacar-bus-api/openapi/blablacar-bus-api-routes-api-openapi.yml
- filename: blablacar-bus-api-stations-api-openapi.yml
  format: yaml
  label: BlaBlaCar Bus API Stations API
  slug: blablacar-bus-api-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blablacar-bus-api/openapi/blablacar-bus-api-stations-api-openapi.yml
- filename: blablacar-bus-api-tickets-api-openapi.yml
  format: yaml
  label: BlaBlaCar Bus API Tickets API
  slug: blablacar-bus-api-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blablacar-bus-api/openapi/blablacar-bus-api-tickets-api-openapi.yml
- filename: blablacar-bus-api-trips-api-openapi.yml
  format: yaml
  label: BlaBlaCar Bus API Trips API
  slug: blablacar-bus-api-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blablacar-bus-api/openapi/blablacar-bus-api-trips-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: blablacar.com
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
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Feb  6 10:54:52 2027 GMT
  host: www.blablacar.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: bus-api.blablacar.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BlaBlaCar Bus API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlaBlaCar Bus API, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BlaBlaCar Bus API
provider_slug: blablacar-bus-api
slug: blablacar-bus-api-domain-security
source_filename: blablacar-bus-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blablacar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:54:52 2027 GMT\n  hsts: null\n- host: bus-api.blablacar.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: blablacar.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blablacar-bus-api/security/blablacar-bus-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Booking
- Bus
- Coach
- Europe
- Mobility
- Ticketing
- Transportation
- Travel
---
