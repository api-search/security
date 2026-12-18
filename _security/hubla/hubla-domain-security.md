---
api_specs:
- filename: hubla-co-productions-api-openapi.yml
  format: yaml
  label: Hubla Co Productions API
  slug: hubla-co-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-co-productions-api-openapi.yml
- filename: hubla-coupons-api-openapi.yml
  format: yaml
  label: Hubla Coupons API
  slug: hubla-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-coupons-api-openapi.yml
- filename: hubla-financial-api-openapi.yml
  format: yaml
  label: Hubla Financial API
  slug: hubla-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-financial-api-openapi.yml
- filename: hubla-integrations-api-openapi.yml
  format: yaml
  label: Hubla Integrations API
  slug: hubla-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-integrations-api-openapi.yml
- filename: hubla-invoices-api-openapi.yml
  format: yaml
  label: Hubla Invoices API
  slug: hubla-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-invoices-api-openapi.yml
- filename: hubla-leads-api-openapi.yml
  format: yaml
  label: Hubla Leads API
  slug: hubla-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-leads-api-openapi.yml
- filename: hubla-members-api-openapi.yml
  format: yaml
  label: Hubla Members API
  slug: hubla-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-members-api-openapi.yml
- filename: hubla-offers-api-openapi.yml
  format: yaml
  label: Hubla Offers API
  slug: hubla-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-offers-api-openapi.yml
- filename: hubla-participants-api-openapi.yml
  format: yaml
  label: Hubla Participants API
  slug: hubla-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-participants-api-openapi.yml
- filename: hubla-products-api-openapi.yml
  format: yaml
  label: Hubla Products API
  slug: hubla-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-products-api-openapi.yml
- filename: hubla-refunds-api-openapi.yml
  format: yaml
  label: Hubla Refunds API
  slug: hubla-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-refunds-api-openapi.yml
- filename: hubla-smart-installments-api-openapi.yml
  format: yaml
  label: Hubla Smart Installments API
  slug: hubla-smart-installments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-smart-installments-api-openapi.yml
- filename: hubla-subscription-api-openapi.yml
  format: yaml
  label: Hubla Subscription API
  slug: hubla-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-subscription-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hub.la
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hubla.com.br
  spf: true
hosts:
- cert_expires: Feb  8 19:10:30 2027 GMT
  host: hub.la
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:02:16 2027 GMT
  host: help.hub.la
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 16:31:59 2027 GMT
  host: backend-bff-public-api.platform.hubla.com.br
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hubla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hubla, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hubla
provider_slug: hubla
slug: hubla-domain-security
source_filename: hubla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hub.la\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:10:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.hub.la\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: backend-bff-public-api.platform.hubla.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:31:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hub.la\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n- domain: hubla.com.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hubla/security/hubla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Checkout
- Creator Economy
- Membership
- Subscriptions
- Webhooks
- Brazil
---
