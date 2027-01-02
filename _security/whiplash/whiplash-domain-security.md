---
api_specs:
- filename: whiplash-bundle-items-api-openapi.yml
  format: yaml
  label: Whiplash Bundle Items API
  slug: whiplash-bundle-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-bundle-items-api-openapi.yml
- filename: whiplash-consumer-returns-api-openapi.yml
  format: yaml
  label: Whiplash Consumer Returns API
  slug: whiplash-consumer-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-consumer-returns-api-openapi.yml
- filename: whiplash-customers-api-openapi.yml
  format: yaml
  label: Whiplash Customers API
  slug: whiplash-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-customers-api-openapi.yml
- filename: whiplash-documents-api-openapi.yml
  format: yaml
  label: Whiplash Documents API
  slug: whiplash-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-documents-api-openapi.yml
- filename: whiplash-items-api-openapi.yml
  format: yaml
  label: Whiplash Items API
  slug: whiplash-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-items-api-openapi.yml
- filename: whiplash-notification-events-api-openapi.yml
  format: yaml
  label: Whiplash Notification Events API
  slug: whiplash-notification-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-notification-events-api-openapi.yml
- filename: whiplash-notification-subscriptions-api-openapi.yml
  format: yaml
  label: Whiplash Notification Subscriptions API
  slug: whiplash-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-notification-subscriptions-api-openapi.yml
- filename: whiplash-orders-api-openapi.yml
  format: yaml
  label: Whiplash Orders API
  slug: whiplash-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-orders-api-openapi.yml
- filename: whiplash-shipnotices-api-openapi.yml
  format: yaml
  label: Whiplash Shipnotices API
  slug: whiplash-shipnotices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-shipnotices-api-openapi.yml
- filename: whiplash-simulate-api-openapi.yml
  format: yaml
  label: Whiplash Simulate API
  slug: whiplash-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiplash/openapi/whiplash-simulate-api-openapi.yml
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
  domain: getwhiplash.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: whiplash.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Jun 20 02:09:07 2027 GMT
  host: www.getwhiplash.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:41:49 2027 GMT
  host: help.whiplash.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.getwhiplash.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Whiplash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whiplash, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Whiplash
provider_slug: whiplash
slug: whiplash-domain-security
source_filename: whiplash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getwhiplash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 02:09:07 2027 GMT\n  hsts: false\n- host: help.whiplash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:41:49 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.getwhiplash.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: getwhiplash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: whiplash.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n\
  \  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whiplash/security/whiplash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fulfillment
- 3PL
- Logistics
- E-Commerce
- Order
- Inventory
- Shipments
- Returns
- Warehousing
---
