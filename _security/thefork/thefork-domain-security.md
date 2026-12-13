---
api_specs:
- filename: thefork-customers-api-openapi.yml
  format: yaml
  label: TheFork Customers API
  slug: thefork-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-customers-api-openapi.yml
- filename: thefork-orders-api-openapi.yml
  format: yaml
  label: TheFork Orders API
  slug: thefork-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-orders-api-openapi.yml
- filename: thefork-reservations-api-openapi.yml
  format: yaml
  label: TheFork Reservations API
  slug: thefork-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reservations-api-openapi.yml
- filename: thefork-reviews-api-openapi.yml
  format: yaml
  label: TheFork Reviews API
  slug: thefork-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reviews-api-openapi.yml
- filename: thefork-booking-flow-api-openapi.yml
  format: yaml
  label: TheFork Booking flow API
  slug: thefork-booking-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-booking-flow-api-openapi.yml
- filename: thefork-create-api-openapi.yml
  format: yaml
  label: TheFork Create API
  slug: thefork-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-create-api-openapi.yml
- filename: thefork-data-api-openapi.yml
  format: yaml
  label: TheFork Data API
  slug: thefork-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-data-api-openapi.yml
- filename: thefork-logo-api-openapi.yml
  format: yaml
  label: TheFork Logo API
  slug: thefork-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-logo-api-openapi.yml
- filename: thefork-phone-api-openapi.yml
  format: yaml
  label: TheFork Phone API
  slug: thefork-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-phone-api-openapi.yml
- filename: thefork-review-flow-api-openapi.yml
  format: yaml
  label: TheFork Review flow API
  slug: thefork-review-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-review-flow-api-openapi.yml
- filename: thefork-1-api-openapi.yml
  format: yaml
  label: TheFork 1 API
  slug: thefork-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-1-api-openapi.yml
- filename: thefork-authentication-api-openapi.yml
  format: yaml
  label: TheFork Authentication API
  slug: thefork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-authentication-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: thefork.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: thefork.io
  spf: true
hosts:
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: www.thefork.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 26 02:05:34 2027 GMT
  host: docs.thefork.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  2 00:15:39 2027 GMT
  host: api.thefork.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TheFork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheFork, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TheFork
provider_slug: thefork
slug: thefork-domain-security
source_filename: thefork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thefork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: null\n- host: docs.thefork.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 02:05:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.thefork.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 00:15:39 2027 GMT\n  hsts: null\ndomains:\n- domain: thefork.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: thefork.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thefork/security/thefork-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Reservations
- Booking
- Dining
- Point-of-Sale
- Marketplace
---
