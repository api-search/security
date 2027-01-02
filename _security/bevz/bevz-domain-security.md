---
api_specs:
- filename: bevz-integrator-users-api-openapi.yml
  format: yaml
  label: Bevz Integrator Users API
  slug: bevz-integrator-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-integrator-users-api-openapi.yml
- filename: bevz-integrators-api-openapi.yml
  format: yaml
  label: Bevz Integrators API
  slug: bevz-integrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-integrators-api-openapi.yml
- filename: bevz-lotto-scratcher-games-api-openapi.yml
  format: yaml
  label: Bevz Lotto Scratcher Games API
  slug: bevz-lotto-scratcher-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-lotto-scratcher-games-api-openapi.yml
- filename: bevz-order-api-openapi.yml
  format: yaml
  label: Bevz Order API
  slug: bevz-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-order-api-openapi.yml
- filename: bevz-pick-a-delivery-service-for-onboarding-api-api-openapi.yml
  format: yaml
  label: Bevz Pick a Delivery Service for Onboarding API
  slug: bevz-pick-a-delivery-service-for-onboarding-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-pick-a-delivery-service-for-onboarding-api-api-openapi.yml
- filename: bevz-store-products-api-openapi.yml
  format: yaml
  label: Bevz Store Products API
  slug: bevz-store-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-store-products-api-openapi.yml
- filename: bevz-stores-api-openapi.yml
  format: yaml
  label: Bevz Stores API
  slug: bevz-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-stores-api-openapi.yml
- filename: bevz-uber-eats-onboarding-api-workflow-api-openapi.yml
  format: yaml
  label: Bevz Uber Eats Onboarding API Workflow API
  slug: bevz-uber-eats-onboarding-api-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-uber-eats-onboarding-api-workflow-api-openapi.yml
- filename: bevz-webhooks-api-openapi.yml
  format: yaml
  label: Bevz Webhooks API
  slug: bevz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevz/openapi/bevz-webhooks-api-openapi.yml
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
  domain: bevz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 14:10:50 2027 GMT
  host: bevz.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 03:02:04 2027 GMT
  host: docs.bevz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 22:07:27 2027 GMT
  host: api.bevz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bevz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bevz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bevz
provider_slug: bevz
slug: bevz-domain-security
source_filename: bevz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bevz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:10:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bevz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:02:04 2027 GMT\n  hsts: false\n- host: api.bevz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:07:27 2027 GMT\n  hsts: null\ndomains:\n- domain: bevz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bevz/security/bevz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Delivery Management
- Liquor Retail
- Convenience Stores
- Point-of-Sale
- Food Delivery
- Retail Technology
- Marketing
- Menu Management
- Order Management
- Webhook
- Integrator API
---
