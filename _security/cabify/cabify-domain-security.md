---
api_specs:
- filename: cabify-delivery-api-openapi.yml
  format: yaml
  label: Cabify Delivery API
  slug: cabify-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-delivery-api-openapi.yml
- filename: cabify-estimates-api-openapi.yml
  format: yaml
  label: Cabify Estimates API
  slug: cabify-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-estimates-api-openapi.yml
- filename: cabify-hubs-api-openapi.yml
  format: yaml
  label: Cabify Hubs API
  slug: cabify-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-hubs-api-openapi.yml
- filename: cabify-journeys-api-openapi.yml
  format: yaml
  label: Cabify Journeys API
  slug: cabify-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-journeys-api-openapi.yml
- filename: cabify-label-api-openapi.yml
  format: yaml
  label: Cabify Label API
  slug: cabify-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-label-api-openapi.yml
- filename: cabify-labels-api-openapi.yml
  format: yaml
  label: Cabify Labels API
  slug: cabify-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-labels-api-openapi.yml
- filename: cabify-parcels-api-openapi.yml
  format: yaml
  label: Cabify Parcels API
  slug: cabify-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-parcels-api-openapi.yml
- filename: cabify-sales-api-openapi.yml
  format: yaml
  label: Cabify Sales API
  slug: cabify-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-sales-api-openapi.yml
- filename: cabify-shipment-api-openapi.yml
  format: yaml
  label: Cabify Shipment API
  slug: cabify-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-shipment-api-openapi.yml
- filename: cabify-shipping-types-api-openapi.yml
  format: yaml
  label: Cabify Shipping Types API
  slug: cabify-shipping-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-shipping-types-api-openapi.yml
- filename: cabify-status-api-openapi.yml
  format: yaml
  label: Cabify Status API
  slug: cabify-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-status-api-openapi.yml
- filename: cabify-users-api-openapi.yml
  format: yaml
  label: Cabify Users API
  slug: cabify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-users-api-openapi.yml
- filename: cabify-webhooks-api-openapi.yml
  format: yaml
  label: Cabify Webhooks API
  slug: cabify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cabify/openapi/cabify-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cabify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - dropbox
  - facebook
  - google
hosts:
- cert_expires: Feb 15 11:37:51 2027 GMT
  host: cabify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 00:44:14 2027 GMT
  host: developers.cabify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 11:37:51 2027 GMT
  host: logistics.api.cabify.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cabify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cabify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cabify
provider_slug: cabify
slug: cabify-domain-security
source_filename: cabify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cabify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:37:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.cabify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:44:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: logistics.api.cabify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:37:51 2027 GMT\n  hsts: null\ndomains:\n- domain: cabify.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cabify/security/cabify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Transportation
- Ride Hailing
- Mobility
- Logistics
- Delivery
- Last Mile Delivery
- Webhook
- OAuth
- Authentication
---
