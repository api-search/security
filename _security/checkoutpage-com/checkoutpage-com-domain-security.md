---
api_specs:
- filename: checkoutpage-com-account-api-openapi.yml
  format: yaml
  label: Checkout Page Account API
  slug: checkoutpage-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-account-api-openapi.yml
- filename: checkoutpage-com-checkout-pages-api-openapi.yml
  format: yaml
  label: Checkout Page Checkout Pages API
  slug: checkoutpage-com-checkout-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-checkout-pages-api-openapi.yml
- filename: checkoutpage-com-coupons-api-openapi.yml
  format: yaml
  label: Checkout Page Coupons API
  slug: checkoutpage-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-coupons-api-openapi.yml
- filename: checkoutpage-com-customers-api-openapi.yml
  format: yaml
  label: Checkout Page Customers API
  slug: checkoutpage-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-customers-api-openapi.yml
- filename: checkoutpage-com-events-api-openapi.yml
  format: yaml
  label: Checkout Page Events API
  slug: checkoutpage-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-events-api-openapi.yml
- filename: checkoutpage-com-files-api-openapi.yml
  format: yaml
  label: Checkout Page Files API
  slug: checkoutpage-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-files-api-openapi.yml
- filename: checkoutpage-com-forms-api-openapi.yml
  format: yaml
  label: Checkout Page Forms API
  slug: checkoutpage-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-forms-api-openapi.yml
- filename: checkoutpage-com-invoices-api-openapi.yml
  format: yaml
  label: Checkout Page Invoices API
  slug: checkoutpage-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-invoices-api-openapi.yml
- filename: checkoutpage-com-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Payments API
  slug: checkoutpage-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-payments-api-openapi.yml
- filename: checkoutpage-com-products-api-openapi.yml
  format: yaml
  label: Checkout Page Products API
  slug: checkoutpage-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-products-api-openapi.yml
- filename: checkoutpage-com-subscription-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Subscription Payments API
  slug: checkoutpage-com-subscription-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscription-payments-api-openapi.yml
- filename: checkoutpage-com-subscriptions-api-openapi.yml
  format: yaml
  label: Checkout Page Subscriptions API
  slug: checkoutpage-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscriptions-api-openapi.yml
- filename: checkoutpage-com-tax-rates-api-openapi.yml
  format: yaml
  label: Checkout Page Tax Rates API
  slug: checkoutpage-com-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-tax-rates-api-openapi.yml
- filename: checkoutpage-com-themes-api-openapi.yml
  format: yaml
  label: Checkout Page Themes API
  slug: checkoutpage-com-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-themes-api-openapi.yml
- filename: checkoutpage-com-webhooks-api-openapi.yml
  format: yaml
  label: Checkout Page Webhooks API
  slug: checkoutpage-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: checkoutpage.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security+caafailure@render.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onrender.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 02:05:11 2027 GMT
  host: checkoutpage.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 15:30:52 2027 GMT
  host: api.checkoutpage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 22:53:10 2027 GMT
  host: checkoutpageapi-staging.onrender.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Checkout Page Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Checkout Page, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Checkout Page
provider_slug: checkoutpage-com
slug: checkoutpage-com-domain-security
source_filename: checkoutpage-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: checkoutpage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:05:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.checkoutpage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:30:52 2027 GMT\n  hsts: null\n- host: checkoutpageapi-staging.onrender.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:53:10 2027 GMT\n  hsts: null\ndomains:\n- domain: checkoutpage.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onrender.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security+caafailure@render.com\"\n  - 0 issue \"digicert.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/checkoutpage-com/security/checkoutpage-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Checkout
- Stripe
- No-Code
- E-Commerce
- Subscription
- Event Ticketing
---
