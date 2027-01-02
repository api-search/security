---
api_specs:
- filename: mealme-carts-api-openapi.yml
  format: yaml
  label: MealMe Carts API
  slug: mealme-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-carts-api-openapi.yml
- filename: mealme-connect-accounts-api-openapi.yml
  format: yaml
  label: MealMe Connect Accounts API
  slug: mealme-connect-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-connect-accounts-api-openapi.yml
- filename: mealme-geocoding-api-openapi.yml
  format: yaml
  label: MealMe Geocoding API
  slug: mealme-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-geocoding-api-openapi.yml
- filename: mealme-orders-api-openapi.yml
  format: yaml
  label: MealMe Orders API
  slug: mealme-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-orders-api-openapi.yml
- filename: mealme-payments-api-openapi.yml
  format: yaml
  label: MealMe Payments API
  slug: mealme-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-payments-api-openapi.yml
- filename: mealme-search-api-openapi.yml
  format: yaml
  label: MealMe Search API
  slug: mealme-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-search-api-openapi.yml
- filename: mealme-stores-api-openapi.yml
  format: yaml
  label: MealMe Stores API
  slug: mealme-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-stores-api-openapi.yml
- filename: mealme-support-chat-api-openapi.yml
  format: yaml
  label: MealMe Support Chat API
  slug: mealme-support-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-support-chat-api-openapi.yml
- filename: mealme-tracking-api-openapi.yml
  format: yaml
  label: MealMe Tracking API
  slug: mealme-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealme/openapi/mealme-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mealme.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar 11 17:49:53 2027 GMT
  host: www.mealme.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 15:01:15 2027 GMT
  host: api.mealme.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MealMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MealMe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MealMe
provider_slug: mealme
slug: mealme-domain-security
source_filename: mealme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mealme.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 17:49:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.mealme.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:01:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mealme.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mealme/security/mealme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Delivery
- Food
- Grocery
- Ordering
- Restaurant
---
