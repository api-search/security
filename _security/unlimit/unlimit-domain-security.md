---
api_specs:
- filename: unlimit-account-details-apms-api-openapi.yml
  format: yaml
  label: Unlimit Account details (APMs) API
  slug: unlimit-account-details-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-account-details-apms-api-openapi.yml
- filename: unlimit-authorization-api-openapi.yml
  format: yaml
  label: Unlimit Authorization API
  slug: unlimit-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-authorization-api-openapi.yml
- filename: unlimit-get-banks-apms-api-openapi.yml
  format: yaml
  label: Unlimit Get banks (APMs) API
  slug: unlimit-get-banks-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-get-banks-apms-api-openapi.yml
- filename: unlimit-invoices-api-openapi.yml
  format: yaml
  label: Unlimit Invoices API
  slug: unlimit-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-invoices-api-openapi.yml
- filename: unlimit-limits-api-openapi.yml
  format: yaml
  label: Unlimit Limits API
  slug: unlimit-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-limits-api-openapi.yml
- filename: unlimit-payment-authentication-api-openapi.yml
  format: yaml
  label: Unlimit Payment authentication API
  slug: unlimit-payment-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payment-authentication-api-openapi.yml
- filename: unlimit-payments-act-oft-api-openapi.yml
  format: yaml
  label: Unlimit Payments (ACT/OFT) API
  slug: unlimit-payments-act-oft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-act-oft-api-openapi.yml
- filename: unlimit-payments-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payments (cards) API
  slug: unlimit-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-cards-api-openapi.yml
- filename: unlimit-payouts-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payouts (cards) API
  slug: unlimit-payouts-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payouts-cards-api-openapi.yml
- filename: unlimit-recurrings-api-openapi.yml
  format: yaml
  label: Unlimit Recurrings API
  slug: unlimit-recurrings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-recurrings-api-openapi.yml
- filename: unlimit-refunds-api-openapi.yml
  format: yaml
  label: Unlimit Refunds API
  slug: unlimit-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-refunds-api-openapi.yml
- filename: unlimit-reports-api-openapi.yml
  format: yaml
  label: Unlimit Reports API
  slug: unlimit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-reports-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: unlimit.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: cardpay.com
  spf: true
hosts:
- cert_expires: Mar  2 00:58:47 2027 GMT
  host: www.unlimit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 00:58:47 2027 GMT
  host: integration.unlimit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 00:31:32 2027 GMT
  host: cardpay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unlimit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unlimit, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Unlimit
provider_slug: unlimit
slug: unlimit-domain-security
source_filename: unlimit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unlimit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:58:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: integration.unlimit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:58:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cardpay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:31:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unlimit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n- domain: cardpay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unlimit/security/unlimit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Payments
- API Platform
- Global
- BaaS
- Payouts
- Card Payments
- Recurring Payments
---
