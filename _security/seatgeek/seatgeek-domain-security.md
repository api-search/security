---
api_specs:
- filename: seatgeek-events-api-openapi.yml
  format: yaml
  label: SeatGeek Events API
  slug: seatgeek-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seatgeek/openapi/seatgeek-events-api-openapi.yml
- filename: seatgeek-performers-api-openapi.yml
  format: yaml
  label: SeatGeek Performers API
  slug: seatgeek-performers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seatgeek/openapi/seatgeek-performers-api-openapi.yml
- filename: seatgeek-recommendations-api-openapi.yml
  format: yaml
  label: SeatGeek Recommendations API
  slug: seatgeek-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seatgeek/openapi/seatgeek-recommendations-api-openapi.yml
- filename: seatgeek-taxonomies-api-openapi.yml
  format: yaml
  label: SeatGeek Taxonomies API
  slug: seatgeek-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seatgeek/openapi/seatgeek-taxonomies-api-openapi.yml
- filename: seatgeek-venues-api-openapi.yml
  format: yaml
  label: SeatGeek Venues API
  slug: seatgeek-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seatgeek/openapi/seatgeek-venues-api-openapi.yml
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
  domain: seatgeek.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Feb  5 07:37:32 2027 GMT
  host: seatgeek.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 07:37:32 2027 GMT
  host: api.seatgeek.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SeatGeek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeatGeek, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SeatGeek
provider_slug: seatgeek
slug: seatgeek-domain-security
source_filename: seatgeek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seatgeek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:37:32 2027 GMT\n  hsts: null\n- host: api.seatgeek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:37:32 2027 GMT\n  hsts: null\ndomains:\n- domain: seatgeek.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seatgeek/security/seatgeek-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Event
- Ticketing
- Live Events
- Concerts
- Sports
- Venues
---
