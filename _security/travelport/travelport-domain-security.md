---
api_specs:
- filename: travelport-booking-api-openapi.yml
  format: yaml
  label: Travelport Booking API
  slug: travelport-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-booking-api-openapi.yml
- filename: travelport-emds-api-openapi.yml
  format: yaml
  label: Travelport EMDs API
  slug: travelport-emds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-emds-api-openapi.yml
- filename: travelport-fare-rules-api-openapi.yml
  format: yaml
  label: Travelport Fare Rules API
  slug: travelport-fare-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-fare-rules-api-openapi.yml
- filename: travelport-modifications-api-openapi.yml
  format: yaml
  label: Travelport Modifications API
  slug: travelport-modifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-modifications-api-openapi.yml
- filename: travelport-pricing-api-openapi.yml
  format: yaml
  label: Travelport Pricing API
  slug: travelport-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-pricing-api-openapi.yml
- filename: travelport-queues-api-openapi.yml
  format: yaml
  label: Travelport Queues API
  slug: travelport-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-queues-api-openapi.yml
- filename: travelport-reservations-api-openapi.yml
  format: yaml
  label: Travelport Reservations API
  slug: travelport-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-reservations-api-openapi.yml
- filename: travelport-search-api-openapi.yml
  format: yaml
  label: Travelport Search API
  slug: travelport-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-search-api-openapi.yml
- filename: travelport-seats-and-ancillaries-api-openapi.yml
  format: yaml
  label: Travelport Seats and Ancillaries API
  slug: travelport-seats-and-ancillaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-seats-and-ancillaries-api-openapi.yml
- filename: travelport-ticketing-api-openapi.yml
  format: yaml
  label: Travelport Ticketing API
  slug: travelport-ticketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-ticketing-api-openapi.yml
- filename: travelport-workbench-api-openapi.yml
  format: yaml
  label: Travelport Workbench API
  slug: travelport-workbench-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelport/openapi/travelport-workbench-api-openapi.yml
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
  domain: travelport.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - hubspot
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: travelport.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 09:29:46 2027 GMT
  host: www.travelport.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 03:48:38 2027 GMT
  host: developer.travelport.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.travelport.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Travelport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Travelport, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Travelport
provider_slug: travelport
slug: travelport-domain-security
source_filename: travelport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.travelport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:29:46 2027 GMT\n  hsts: false\n- host: developer.travelport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 03:48:38 2027 GMT\n  hsts: false\n- host: api.travelport.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: travelport.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: travelport.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelport/security/travelport-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Travel Technology
- Reservations
- GDS
- NDC
- Flights
- Hotels
- Payments
---
