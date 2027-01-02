---
api_specs:
- filename: openpayments-io-account-information-service-ais-api-openapi.yml
  format: yaml
  label: Open Payments Account Information Service (AIS) API
  slug: openpayments-io-account-information-service-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-account-information-service-ais-api-openapi.yml
- filename: openpayments-io-aspsp-information-service-api-openapi.yml
  format: yaml
  label: Open Payments ASPSP Information Service API
  slug: openpayments-io-aspsp-information-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-aspsp-information-service-api-openapi.yml
- filename: openpayments-io-bankgiro-lookup-api-openapi.yml
  format: yaml
  label: Open Payments Bankgiro Lookup API
  slug: openpayments-io-bankgiro-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-bankgiro-lookup-api-openapi.yml
- filename: openpayments-io-consent-service-api-openapi.yml
  format: yaml
  label: Open Payments Consent Service API
  slug: openpayments-io-consent-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-consent-service-api-openapi.yml
- filename: openpayments-io-fx-connect-api-openapi.yml
  format: yaml
  label: Open Payments FX Connect API
  slug: openpayments-io-fx-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-fx-connect-api-openapi.yml
- filename: openpayments-io-iso-payments-api-openapi.yml
  format: yaml
  label: Open Payments ISO Payments API
  slug: openpayments-io-iso-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-iso-payments-api-openapi.yml
- filename: openpayments-io-kyc-service-api-openapi.yml
  format: yaml
  label: Open Payments KYC Service API
  slug: openpayments-io-kyc-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-kyc-service-api-openapi.yml
- filename: openpayments-io-payment-initiation-service-pis-api-openapi.yml
  format: yaml
  label: Open Payments Payment Initiation Service (PIS) API
  slug: openpayments-io-payment-initiation-service-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-payment-initiation-service-pis-api-openapi.yml
- filename: openpayments-io-payout-service-api-openapi.yml
  format: yaml
  label: Open Payments Payout Service API
  slug: openpayments-io-payout-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-payout-service-api-openapi.yml
- filename: openpayments-io-sepa-direct-debit-api-openapi.yml
  format: yaml
  label: Open Payments SEPA Direct Debit API
  slug: openpayments-io-sepa-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-sepa-direct-debit-api-openapi.yml
- filename: openpayments-io-verification-of-payee-vop-api-openapi.yml
  format: yaml
  label: Open Payments Verification of Payee (VoP) API
  slug: openpayments-io-verification-of-payee-vop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpayments-io/openapi/openpayments-io-verification-of-payee-vop-api-openapi.yml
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
  domain: openpayments.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openbankingplatform.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 00:30:45 2027 GMT
  host: openpayments.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: docs.openpayments.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:10:25 2027 GMT
  host: api.openbankingplatform.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Open Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Payments, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Open Payments
provider_slug: openpayments-io
slug: openpayments-io-domain-security
source_filename: openpayments-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openpayments.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:30:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.openpayments.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: false\n- host: api.openbankingplatform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:10:25 2027 GMT\n  hsts: null\ndomains:\n- domain: openpayments.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: openbankingplatform.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openpayments-io/security/openpayments-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Banking
- Fintech
---
