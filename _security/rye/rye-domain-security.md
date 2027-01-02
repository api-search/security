---
api_specs:
- filename: rye-betas-api-openapi.yml
  format: yaml
  label: Rye Betas API
  slug: rye-betas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-betas-api-openapi.yml
- filename: rye-billing-api-openapi.yml
  format: yaml
  label: Rye Billing API
  slug: rye-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-billing-api-openapi.yml
- filename: rye-brands-api-openapi.yml
  format: yaml
  label: Rye Brands API
  slug: rye-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-brands-api-openapi.yml
- filename: rye-checkout-intents-api-openapi.yml
  format: yaml
  label: Rye Checkout Intents API
  slug: rye-checkout-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-checkout-intents-api-openapi.yml
- filename: rye-commissions-api-openapi.yml
  format: yaml
  label: Rye Commissions API
  slug: rye-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-commissions-api-openapi.yml
- filename: rye-events-api-openapi.yml
  format: yaml
  label: Rye Events API
  slug: rye-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-events-api-openapi.yml
- filename: rye-merchant-connectors-api-openapi.yml
  format: yaml
  label: Rye Merchant Connectors API
  slug: rye-merchant-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-merchant-connectors-api-openapi.yml
- filename: rye-orders-api-openapi.yml
  format: yaml
  label: Rye Orders API
  slug: rye-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-orders-api-openapi.yml
- filename: rye-payment-gateways-api-openapi.yml
  format: yaml
  label: Rye Payment Gateways API
  slug: rye-payment-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-payment-gateways-api-openapi.yml
- filename: rye-products-api-openapi.yml
  format: yaml
  label: Rye Products API
  slug: rye-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-products-api-openapi.yml
- filename: rye-returns-api-openapi.yml
  format: yaml
  label: Rye Returns API
  slug: rye-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-returns-api-openapi.yml
- filename: rye-shipments-api-openapi.yml
  format: yaml
  label: Rye Shipments API
  slug: rye-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-shipments-api-openapi.yml
- filename: rye-test-helpers-api-openapi.yml
  format: yaml
  label: Rye Test Helpers API
  slug: rye-test-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye/openapi/rye-test-helpers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rye.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Feb  2 13:35:54 2027 GMT
  host: www.rye.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:35:23 2027 GMT
  host: rye.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.rye.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rye Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rye, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rye
provider_slug: rye
slug: rye-domain-security
source_filename: rye-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rye.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:35:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rye.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:35:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rye.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rye.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rye/security/rye-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- E-Commerce
- Checkout
- Payments
- Agentic Commerce
- AI Agents
- Universal Checkout
- Shopping
---
