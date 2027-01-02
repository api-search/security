---
api_specs:
- filename: finix-authorizations-api-openapi.yml
  format: yaml
  label: Finix Authorizations API
  slug: finix-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-authorizations-api-openapi.yml
- filename: finix-balance-transfers-api-openapi.yml
  format: yaml
  label: Finix Balance Transfers API
  slug: finix-balance-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-balance-transfers-api-openapi.yml
- filename: finix-compliance-forms-api-openapi.yml
  format: yaml
  label: Finix Compliance Forms API
  slug: finix-compliance-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-compliance-forms-api-openapi.yml
- filename: finix-devices-api-openapi.yml
  format: yaml
  label: Finix Devices API
  slug: finix-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-devices-api-openapi.yml
- filename: finix-disputes-api-openapi.yml
  format: yaml
  label: Finix Disputes API
  slug: finix-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-disputes-api-openapi.yml
- filename: finix-fee-profiles-api-openapi.yml
  format: yaml
  label: Finix Fee Profiles API
  slug: finix-fee-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-fee-profiles-api-openapi.yml
- filename: finix-files-api-openapi.yml
  format: yaml
  label: Finix Files API
  slug: finix-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-files-api-openapi.yml
- filename: finix-identities-api-openapi.yml
  format: yaml
  label: Finix Identities API
  slug: finix-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-identities-api-openapi.yml
- filename: finix-instrument-updates-api-openapi.yml
  format: yaml
  label: Finix Instrument Updates API
  slug: finix-instrument-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-instrument-updates-api-openapi.yml
- filename: finix-merchant-profiles-api-openapi.yml
  format: yaml
  label: Finix Merchant Profiles API
  slug: finix-merchant-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-merchant-profiles-api-openapi.yml
- filename: finix-merchants-api-openapi.yml
  format: yaml
  label: Finix Merchants API
  slug: finix-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-merchants-api-openapi.yml
- filename: finix-onboarding-forms-api-openapi.yml
  format: yaml
  label: Finix Onboarding Forms API
  slug: finix-onboarding-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-onboarding-forms-api-openapi.yml
- filename: finix-payment-instruments-api-openapi.yml
  format: yaml
  label: Finix Payment Instruments API
  slug: finix-payment-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-payment-instruments-api-openapi.yml
- filename: finix-payout-profiles-api-openapi.yml
  format: yaml
  label: Finix Payout Profiles API
  slug: finix-payout-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-payout-profiles-api-openapi.yml
- filename: finix-settlements-api-openapi.yml
  format: yaml
  label: Finix Settlements API
  slug: finix-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-settlements-api-openapi.yml
- filename: finix-split-transfers-api-openapi.yml
  format: yaml
  label: Finix Split Transfers API
  slug: finix-split-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-split-transfers-api-openapi.yml
- filename: finix-transfers-api-openapi.yml
  format: yaml
  label: Finix Transfers API
  slug: finix-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-transfers-api-openapi.yml
- filename: finix-verifications-api-openapi.yml
  format: yaml
  label: Finix Verifications API
  slug: finix-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-verifications-api-openapi.yml
- filename: finix-webhooks-api-openapi.yml
  format: yaml
  label: Finix Webhooks API
  slug: finix-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finix/openapi/finix-webhooks-api-openapi.yml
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
  domain: finix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: live-payments-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: finix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 21:42:09 2027 GMT
  host: docs.finix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: finix.live-payments-api.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Finix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Finix
provider_slug: finix
slug: finix-domain-security
source_filename: finix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: false\n- host: docs.finix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 21:42:09 2027 GMT\n  hsts: false\n- host: finix.live-payments-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: finix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: live-payments-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finix/security/finix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Payment Processing
- Payment Facilitation
- Merchant Onboarding
- Payouts
- Marketplace
- Embedded Finance
- ACH
- Card Acceptance
- PCI DSS
---
