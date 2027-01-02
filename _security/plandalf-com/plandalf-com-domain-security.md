---
api_specs:
- filename: plandalf-com-affiliate-sales-api-openapi.yml
  format: yaml
  label: Plandalf Affiliate sales API
  slug: plandalf-com-affiliate-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-affiliate-sales-api-openapi.yml
- filename: plandalf-com-checkouts-api-openapi.yml
  format: yaml
  label: Plandalf Checkouts API
  slug: plandalf-com-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-checkouts-api-openapi.yml
- filename: plandalf-com-customers-api-openapi.yml
  format: yaml
  label: Plandalf Customers API
  slug: plandalf-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-customers-api-openapi.yml
- filename: plandalf-com-discounts-api-openapi.yml
  format: yaml
  label: Plandalf Discounts API
  slug: plandalf-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-discounts-api-openapi.yml
- filename: plandalf-com-links-api-openapi.yml
  format: yaml
  label: Plandalf Links API
  slug: plandalf-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-links-api-openapi.yml
- filename: plandalf-com-offers-api-openapi.yml
  format: yaml
  label: Plandalf Offers API
  slug: plandalf-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-offers-api-openapi.yml
- filename: plandalf-com-organization-api-openapi.yml
  format: yaml
  label: Plandalf Organization API
  slug: plandalf-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-organization-api-openapi.yml
- filename: plandalf-com-prices-api-openapi.yml
  format: yaml
  label: Plandalf Prices API
  slug: plandalf-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-prices-api-openapi.yml
- filename: plandalf-com-products-api-openapi.yml
  format: yaml
  label: Plandalf Products API
  slug: plandalf-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-products-api-openapi.yml
- filename: plandalf-com-site-connection-api-openapi.yml
  format: yaml
  label: Plandalf Site connection API
  slug: plandalf-com-site-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-site-connection-api-openapi.yml
- filename: plandalf-com-subscriptions-api-openapi.yml
  format: yaml
  label: Plandalf Subscriptions API
  slug: plandalf-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-subscriptions-api-openapi.yml
- filename: plandalf-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Plandalf Webhook endpoints API
  slug: plandalf-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plandalf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 11:08:17 2027 GMT
  host: plandalf.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plandalf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plandalf, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plandalf
provider_slug: plandalf-com
slug: plandalf-com-domain-security
source_filename: plandalf-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plandalf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:08:17 2027 GMT\n  hsts: false\ndomains:\n- domain: plandalf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plandalf-com/security/plandalf-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Checkout
- Payments
- Subscription
- Promotions
- Affiliates
- Automation
- Webhook
- Stripe
---
