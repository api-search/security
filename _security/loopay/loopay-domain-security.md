---
api_specs:
- filename: loopay-affiliate-api-openapi.yml
  format: yaml
  label: Loopay Affiliate API
  slug: loopay-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-affiliate-api-openapi.yml
- filename: loopay-bank-api-openapi.yml
  format: yaml
  label: Loopay Bank API
  slug: loopay-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-bank-api-openapi.yml
- filename: loopay-company-api-openapi.yml
  format: yaml
  label: Loopay Company API
  slug: loopay-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-company-api-openapi.yml
- filename: loopay-companyproduct-api-openapi.yml
  format: yaml
  label: Loopay CompanyProduct API
  slug: loopay-companyproduct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-companyproduct-api-openapi.yml
- filename: loopay-country-api-openapi.yml
  format: yaml
  label: Loopay Country API
  slug: loopay-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-country-api-openapi.yml
- filename: loopay-currency-api-openapi.yml
  format: yaml
  label: Loopay Currency API
  slug: loopay-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-currency-api-openapi.yml
- filename: loopay-movements-api-openapi.yml
  format: yaml
  label: Loopay Movements API
  slug: loopay-movements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-movements-api-openapi.yml
- filename: loopay-paidmethods-api-openapi.yml
  format: yaml
  label: Loopay PaidMethods API
  slug: loopay-paidmethods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-paidmethods-api-openapi.yml
- filename: loopay-payin-api-openapi.yml
  format: yaml
  label: Loopay PayIn API
  slug: loopay-payin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-payin-api-openapi.yml
- filename: loopay-payout-api-openapi.yml
  format: yaml
  label: Loopay Payout API
  slug: loopay-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-payout-api-openapi.yml
- filename: loopay-physicalpoint-api-openapi.yml
  format: yaml
  label: Loopay PhysicalPoint API
  slug: loopay-physicalpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-physicalpoint-api-openapi.yml
- filename: loopay-sourcesofpayment-api-openapi.yml
  format: yaml
  label: Loopay SourcesOfPayment API
  slug: loopay-sourcesofpayment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-sourcesofpayment-api-openapi.yml
- filename: loopay-sourcesofpaymentadmin-api-openapi.yml
  format: yaml
  label: Loopay SourcesOfPaymentAdmin API
  slug: loopay-sourcesofpaymentadmin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-sourcesofpaymentadmin-api-openapi.yml
- filename: loopay-user-api-openapi.yml
  format: yaml
  label: Loopay User API
  slug: loopay-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-user-api-openapi.yml
- filename: loopay-document-type-api-openapi.yml
  format: yaml
  label: Loopay Document type API
  slug: loopay-document-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopay/openapi/loopay-document-type-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: loopay.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: api.loopay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Loopay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loopay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Loopay
provider_slug: loopay
slug: loopay-domain-security
source_filename: loopay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: api.loopay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: loopay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopay/security/loopay-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Payments
- Fintech
- Banking as a Service
- Cross-Border Payments
- Payouts
- Treasury
- Latin America
---
