---
api_specs:
- filename: hostaway-listings-api-openapi.yml
  format: yaml
  label: Hostaway Listings API
  slug: hostaway-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-listings-api-openapi.yml
- filename: hostaway-reservations-api-openapi.yml
  format: yaml
  label: Hostaway Reservations API
  slug: hostaway-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-reservations-api-openapi.yml
- filename: hostaway-calendar-api-openapi.yml
  format: yaml
  label: Hostaway Calendar API
  slug: hostaway-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-calendar-api-openapi.yml
- filename: hostaway-webhooks-api-openapi.yml
  format: yaml
  label: Hostaway Webhooks API
  slug: hostaway-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-webhooks-api-openapi.yml
- filename: hostaway-listing-amenities-api-openapi.yml
  format: yaml
  label: Hostaway Listing Amenities API
  slug: hostaway-listing-amenities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-listing-amenities-api-openapi.yml
- filename: hostaway-listing-bed-types-api-openapi.yml
  format: yaml
  label: Hostaway Listing Bed Types API
  slug: hostaway-listing-bed-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-listing-bed-types-api-openapi.yml
- filename: hostaway-listing-images-api-openapi.yml
  format: yaml
  label: Hostaway Listing Images API
  slug: hostaway-listing-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-listing-images-api-openapi.yml
- filename: hostaway-reservation-coupons-api-openapi.yml
  format: yaml
  label: Hostaway Reservation Coupons API
  slug: hostaway-reservation-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-reservation-coupons-api-openapi.yml
- filename: hostaway-reservation-fees-api-openapi.yml
  format: yaml
  label: Hostaway Reservation Fees API
  slug: hostaway-reservation-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-reservation-fees-api-openapi.yml
- filename: hostaway-reservation-units-api-openapi.yml
  format: yaml
  label: Hostaway Reservation Units API
  slug: hostaway-reservation-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostaway/openapi/hostaway-reservation-units-api-openapi.yml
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
  domain: hostaway.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: www.hostaway.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.hostaway.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hostaway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hostaway, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hostaway
provider_slug: hostaway
slug: hostaway-domain-security
source_filename: hostaway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hostaway.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hostaway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hostaway.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hostaway/security/hostaway-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vacation Rentals
- Short-Term Rental
- Property Management
- Channel Manager
- Airbnb
- Vrbo
- Booking.com
- Expedia
- Software-as-a-Service
---
