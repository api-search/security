---
api_specs:
- filename: eat-app-concierge-availability-api-openapi.yml
  format: yaml
  label: Eat App Concierge - Availability API
  slug: eat-app-concierge-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-concierge-availability-api-openapi.yml
- filename: eat-app-concierge-guests-api-openapi.yml
  format: yaml
  label: Eat App Concierge - Guests API
  slug: eat-app-concierge-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-concierge-guests-api-openapi.yml
- filename: eat-app-concierge-reference-api-openapi.yml
  format: yaml
  label: Eat App Concierge - Reference API
  slug: eat-app-concierge-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-concierge-reference-api-openapi.yml
- filename: eat-app-concierge-reservations-api-openapi.yml
  format: yaml
  label: Eat App Concierge - Reservations API
  slug: eat-app-concierge-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-concierge-reservations-api-openapi.yml
- filename: eat-app-partner-availability-api-openapi.yml
  format: yaml
  label: Eat App Partner - Availability API
  slug: eat-app-partner-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-partner-availability-api-openapi.yml
- filename: eat-app-partner-reservations-api-openapi.yml
  format: yaml
  label: Eat App Partner - Reservations API
  slug: eat-app-partner-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-partner-reservations-api-openapi.yml
- filename: eat-app-tables-and-floor-plans-modeled-api-openapi.yml
  format: yaml
  label: Eat App Tables and Floor Plans (Modeled) API
  slug: eat-app-tables-and-floor-plans-modeled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eat-app/openapi/eat-app-tables-and-floor-plans-modeled-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@eatapp.co"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eatapp.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 16 04:28:58 2027 GMT
  host: eatapp.co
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
- cert_expires: Feb 13 21:13:29 2027 GMT
  host: restaurant.eatapp.co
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
- cert_expires: Feb 16 04:28:58 2027 GMT
  host: api.eatapp.co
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
name: Eat App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eat App, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Eat App
provider_slug: eat-app
slug: eat-app-domain-security
source_filename: eat-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eatapp.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:28:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: restaurant.eatapp.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:13:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eatapp.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:28:58 2027 GMT\n  hsts: null\ndomains:\n- domain: eatapp.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0\
  \ issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@eatapp.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eat-app/security/eat-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Restaurant
- Reservations
- Table Management
- Hospitality
- Booking
- Guest CRM
- Availability
- Reservation
- Software-as-a-Service
---
