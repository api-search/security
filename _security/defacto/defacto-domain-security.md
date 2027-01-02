---
api_specs:
- filename: defacto-accounting-api-openapi.yml
  format: yaml
  label: Defacto Accounting API
  slug: defacto-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-accounting-api-openapi.yml
- filename: defacto-billing-api-openapi.yml
  format: yaml
  label: Defacto Billing API
  slug: defacto-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-billing-api-openapi.yml
- filename: defacto-business-and-accounts-api-openapi.yml
  format: yaml
  label: Defacto Business and accounts API
  slug: defacto-business-and-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-business-and-accounts-api-openapi.yml
- filename: defacto-counterparty-api-openapi.yml
  format: yaml
  label: Defacto Counterparty API
  slug: defacto-counterparty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-counterparty-api-openapi.yml
- filename: defacto-credit-card-api-openapi.yml
  format: yaml
  label: Defacto Credit card API
  slug: defacto-credit-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-credit-card-api-openapi.yml
- filename: defacto-eligibility-and-credit-limit-api-openapi.yml
  format: yaml
  label: Defacto Eligibility and credit limit API
  slug: defacto-eligibility-and-credit-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-eligibility-and-credit-limit-api-openapi.yml
- filename: defacto-financial-product-api-openapi.yml
  format: yaml
  label: Defacto Financial product API
  slug: defacto-financial-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-financial-product-api-openapi.yml
- filename: defacto-invoice-api-openapi.yml
  format: yaml
  label: Defacto Invoice API
  slug: defacto-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-invoice-api-openapi.yml
- filename: defacto-loan-api-openapi.yml
  format: yaml
  label: Defacto Loan API
  slug: defacto-loan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-loan-api-openapi.yml
- filename: defacto-onboarding-api-openapi.yml
  format: yaml
  label: Defacto Onboarding API
  slug: defacto-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-onboarding-api-openapi.yml
- filename: defacto-payment-api-openapi.yml
  format: yaml
  label: Defacto Payment API
  slug: defacto-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-payment-api-openapi.yml
- filename: defacto-recollection-api-openapi.yml
  format: yaml
  label: Defacto Recollection API
  slug: defacto-recollection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-recollection-api-openapi.yml
- filename: defacto-repay-api-openapi.yml
  format: yaml
  label: Defacto Repay API
  slug: defacto-repay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-repay-api-openapi.yml
- filename: defacto-sharing-business-data-api-openapi.yml
  format: yaml
  label: Defacto Sharing business data API
  slug: defacto-sharing-business-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-sharing-business-data-api-openapi.yml
- filename: defacto-subscription-api-openapi.yml
  format: yaml
  label: Defacto Subscription API
  slug: defacto-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-subscription-api-openapi.yml
- filename: defacto-testing-api-openapi.yml
  format: yaml
  label: Defacto Testing API
  slug: defacto-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-testing-api-openapi.yml
- filename: defacto-translation-api-openapi.yml
  format: yaml
  label: Defacto Translation API
  slug: defacto-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-translation-api-openapi.yml
- filename: defacto-webhook-api-openapi.yml
  format: yaml
  label: Defacto Webhook API
  slug: defacto-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defacto/openapi/defacto-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@getdefacto.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getdefacto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 23 20:27:08 2027 GMT
  host: www.getdefacto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 09:10:00 2027 GMT
  host: developers.getdefacto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 19:17:18 2027 GMT
  host: api.getdefacto.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Defacto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defacto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Defacto
provider_slug: defacto
slug: defacto-domain-security
source_filename: defacto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getdefacto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:27:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.getdefacto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getdefacto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: getdefacto.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  -\
  \ 0 iodef \"mailto:security@getdefacto.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defacto/security/defacto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Working Capital
- Invoice Financing
- Credit
- B2B Payments
- Small Business
- France
- Europe
---
