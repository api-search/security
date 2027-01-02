---
api_specs:
- filename: prosperstack-customer-portal-api-openapi.yml
  format: yaml
  label: ProsperStack Customer Portal API
  slug: prosperstack-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-customer-portal-api-openapi.yml
- filename: prosperstack-events-api-openapi.yml
  format: yaml
  label: ProsperStack Events API
  slug: prosperstack-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-events-api-openapi.yml
- filename: prosperstack-flow-sessions-api-openapi.yml
  format: yaml
  label: ProsperStack Flow Sessions API
  slug: prosperstack-flow-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-flow-sessions-api-openapi.yml
- filename: prosperstack-flows-api-openapi.yml
  format: yaml
  label: ProsperStack Flows API
  slug: prosperstack-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-flows-api-openapi.yml
- filename: prosperstack-offer-links-api-openapi.yml
  format: yaml
  label: ProsperStack Offer Links API
  slug: prosperstack-offer-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-offer-links-api-openapi.yml
- filename: prosperstack-offers-api-openapi.yml
  format: yaml
  label: ProsperStack Offers API
  slug: prosperstack-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-offers-api-openapi.yml
- filename: prosperstack-payments-api-openapi.yml
  format: yaml
  label: ProsperStack Payments API
  slug: prosperstack-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-payments-api-openapi.yml
- filename: prosperstack-properties-api-openapi.yml
  format: yaml
  label: ProsperStack Properties API
  slug: prosperstack-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-properties-api-openapi.yml
- filename: prosperstack-subscribers-api-openapi.yml
  format: yaml
  label: ProsperStack Subscribers API
  slug: prosperstack-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-subscribers-api-openapi.yml
- filename: prosperstack-subscriptions-api-openapi.yml
  format: yaml
  label: ProsperStack Subscriptions API
  slug: prosperstack-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-subscriptions-api-openapi.yml
- filename: prosperstack-webhooks-api-openapi.yml
  format: yaml
  label: ProsperStack Webhooks API
  slug: prosperstack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosperstack/openapi/prosperstack-webhooks-api-openapi.yml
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
  domain: prosperstack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Jan 18 02:14:22 2027 GMT
  host: prosperstack.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 06:42:37 2027 GMT
  host: developers.prosperstack.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:17:54 2027 GMT
  host: api.prosperstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ProsperStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProsperStack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ProsperStack
provider_slug: prosperstack
slug: prosperstack-domain-security
source_filename: prosperstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prosperstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:14:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.prosperstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:42:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prosperstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:17:54 2027 GMT\n  hsts: null\ndomains:\n- domain: prosperstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prosperstack/security/prosperstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retention
- Subscription
- Analytics
- Software-as-a-Service
---
