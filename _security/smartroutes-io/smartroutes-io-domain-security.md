---
api_specs:
- filename: smartroutes-io-booking-api-openapi.yml
  format: yaml
  label: SmartRoutes Booking API
  slug: smartroutes-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-booking-api-openapi.yml
- filename: smartroutes-io-capacities-api-openapi.yml
  format: yaml
  label: SmartRoutes Capacities API
  slug: smartroutes-io-capacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-capacities-api-openapi.yml
- filename: smartroutes-io-custom-fields-api-openapi.yml
  format: yaml
  label: SmartRoutes Custom Fields API
  slug: smartroutes-io-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-custom-fields-api-openapi.yml
- filename: smartroutes-io-customers-api-openapi.yml
  format: yaml
  label: SmartRoutes Customers API
  slug: smartroutes-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-customers-api-openapi.yml
- filename: smartroutes-io-driver-questionnaires-api-openapi.yml
  format: yaml
  label: SmartRoutes Driver Questionnaires API
  slug: smartroutes-io-driver-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-driver-questionnaires-api-openapi.yml
- filename: smartroutes-io-notification-tasks-api-openapi.yml
  format: yaml
  label: SmartRoutes Notification Tasks API
  slug: smartroutes-io-notification-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notification-tasks-api-openapi.yml
- filename: smartroutes-io-notifications-api-openapi.yml
  format: yaml
  label: SmartRoutes Notifications API
  slug: smartroutes-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notifications-api-openapi.yml
- filename: smartroutes-io-order-statuses-api-openapi.yml
  format: yaml
  label: SmartRoutes Order Statuses API
  slug: smartroutes-io-order-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-order-statuses-api-openapi.yml
- filename: smartroutes-io-orders-api-openapi.yml
  format: yaml
  label: SmartRoutes Orders API
  slug: smartroutes-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-orders-api-openapi.yml
- filename: smartroutes-io-plans-api-openapi.yml
  format: yaml
  label: SmartRoutes Plans API
  slug: smartroutes-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-plans-api-openapi.yml
- filename: smartroutes-io-proof-of-delivery-api-openapi.yml
  format: yaml
  label: SmartRoutes Proof of Delivery API
  slug: smartroutes-io-proof-of-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-proof-of-delivery-api-openapi.yml
- filename: smartroutes-io-routes-api-openapi.yml
  format: yaml
  label: SmartRoutes Routes API
  slug: smartroutes-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-routes-api-openapi.yml
- filename: smartroutes-io-third-parties-api-openapi.yml
  format: yaml
  label: SmartRoutes Third Parties API
  slug: smartroutes-io-third-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-third-parties-api-openapi.yml
- filename: smartroutes-io-vehicles-api-openapi.yml
  format: yaml
  label: SmartRoutes Vehicles API
  slug: smartroutes-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-vehicles-api-openapi.yml
- filename: smartroutes-io-webhooks-api-openapi.yml
  format: yaml
  label: SmartRoutes Webhooks API
  slug: smartroutes-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-webhooks-api-openapi.yml
- filename: smartroutes-io-zone-groups-api-openapi.yml
  format: yaml
  label: SmartRoutes Zone Groups API
  slug: smartroutes-io-zone-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-zone-groups-api-openapi.yml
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
  domain: smartroutes.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 12:07:06 2027 GMT
  host: smartroutes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 09:28:09 2027 GMT
  host: api.smartroutes.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SmartRoutes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartRoutes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SmartRoutes
provider_slug: smartroutes-io
slug: smartroutes-io-domain-security
source_filename: smartroutes-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartroutes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:07:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartroutes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 09:28:09 2027 GMT\n  hsts: null\ndomains:\n- domain: smartroutes.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartroutes-io/security/smartroutes-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Delivery
- Route Planning
- Software-as-a-Service
- Smart Routes
---
