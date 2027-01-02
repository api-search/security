---
api_specs:
- filename: braintree-webhooks-asyncapi.yml
  format: yaml
  label: Braintree Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/braintree/asyncapi/braintree-webhooks-asyncapi.yml
- filename: braintree-add-ons-api-openapi.yml
  format: yaml
  label: braintree Add-Ons API
  slug: braintree-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-add-ons-api-openapi.yml
- filename: braintree-client-tokens-api-openapi.yml
  format: yaml
  label: braintree Client Tokens API
  slug: braintree-client-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-client-tokens-api-openapi.yml
- filename: braintree-customers-api-openapi.yml
  format: yaml
  label: braintree Customers API
  slug: braintree-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-customers-api-openapi.yml
- filename: braintree-discounts-api-openapi.yml
  format: yaml
  label: braintree Discounts API
  slug: braintree-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-discounts-api-openapi.yml
- filename: braintree-disputes-api-openapi.yml
  format: yaml
  label: braintree Disputes API
  slug: braintree-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-disputes-api-openapi.yml
- filename: braintree-payment-methods-api-openapi.yml
  format: yaml
  label: braintree Payment Methods API
  slug: braintree-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-payment-methods-api-openapi.yml
- filename: braintree-plans-api-openapi.yml
  format: yaml
  label: braintree Plans API
  slug: braintree-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-plans-api-openapi.yml
- filename: braintree-subscriptions-api-openapi.yml
  format: yaml
  label: braintree Subscriptions API
  slug: braintree-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-subscriptions-api-openapi.yml
- filename: braintree-transactions-api-openapi.yml
  format: yaml
  label: braintree Transactions API
  slug: braintree-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braintree/openapi/braintree-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "visa.com"
  - 0 issue "digicert.com"
  - 0 issue "quovadisglobal.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: paypal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - globalsign
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: braintree-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: developer.paypal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: payments.braintree-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.braintreegateway.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Braintree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Braintree, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Braintree
provider_slug: braintree
slug: braintree-domain-security
source_filename: braintree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.paypal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: payments.braintree-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\n- host: api.braintreegateway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paypal.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"visa.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"quovadisglobal.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - globalsign\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: braintree-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/braintree/security/braintree-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Transaction
- Mobile
- Subscription
- Payment Processing
---
