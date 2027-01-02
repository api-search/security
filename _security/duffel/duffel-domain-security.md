---
api_specs:
- filename: duffel-ancillaries-api-openapi.yml
  format: yaml
  label: Duffel Ancillaries API
  slug: duffel-ancillaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-ancillaries-api-openapi.yml
- filename: duffel-offer-requests-api-openapi.yml
  format: yaml
  label: Duffel Offer Requests API
  slug: duffel-offer-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-offer-requests-api-openapi.yml
- filename: duffel-offers-api-openapi.yml
  format: yaml
  label: Duffel Offers API
  slug: duffel-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-offers-api-openapi.yml
- filename: duffel-order-cancellations-api-openapi.yml
  format: yaml
  label: Duffel Order Cancellations API
  slug: duffel-order-cancellations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-order-cancellations-api-openapi.yml
- filename: duffel-order-changes-api-openapi.yml
  format: yaml
  label: Duffel Order Changes API
  slug: duffel-order-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-order-changes-api-openapi.yml
- filename: duffel-orders-api-openapi.yml
  format: yaml
  label: Duffel Orders API
  slug: duffel-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-orders-api-openapi.yml
- filename: duffel-payments-api-openapi.yml
  format: yaml
  label: Duffel Payments API
  slug: duffel-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-payments-api-openapi.yml
- filename: duffel-seat-maps-api-openapi.yml
  format: yaml
  label: Duffel Seat Maps API
  slug: duffel-seat-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-seat-maps-api-openapi.yml
- filename: duffel-stays-api-openapi.yml
  format: yaml
  label: Duffel Stays API
  slug: duffel-stays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-stays-api-openapi.yml
- filename: duffel-webhooks-api-openapi.yml
  format: yaml
  label: Duffel Webhooks API
  slug: duffel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffel/openapi/duffel-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: duffel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 08:46:13 2027 GMT
  host: duffel.com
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
- cert_expires: Feb 26 19:12:21 2027 GMT
  host: api.duffel.com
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
name: Duffel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duffel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Duffel
provider_slug: duffel
slug: duffel-domain-security
source_filename: duffel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duffel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.duffel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:12:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: duffel.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duffel/security/duffel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- Flights
- Hotels
- Booking
- Payments
---
