---
api_specs:
- filename: apexxfintech-alternative-payment-methods-api-openapi.yml
  format: yaml
  label: Apexxfintech Alternative Payment Methods API
  slug: apexxfintech-alternative-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-alternative-payment-methods-api-openapi.yml
- filename: apexxfintech-buy-now-pay-later-api-openapi.yml
  format: yaml
  label: Apexxfintech Buy Now Pay Later API
  slug: apexxfintech-buy-now-pay-later-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-buy-now-pay-later-api-openapi.yml
- filename: apexxfintech-create-and-manage-card-token-api-openapi.yml
  format: yaml
  label: Apexxfintech Create And Manage Card Token API
  slug: apexxfintech-create-and-manage-card-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-create-and-manage-card-token-api-openapi.yml
- filename: apexxfintech-credit-transaction-api-openapi.yml
  format: yaml
  label: Apexxfintech Credit Transaction API
  slug: apexxfintech-credit-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-credit-transaction-api-openapi.yml
- filename: apexxfintech-get-transactions-api-openapi.yml
  format: yaml
  label: Apexxfintech Get Transactions API
  slug: apexxfintech-get-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-get-transactions-api-openapi.yml
- filename: apexxfintech-hosted-token-api-openapi.yml
  format: yaml
  label: Apexxfintech Hosted Token API
  slug: apexxfintech-hosted-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-hosted-token-api-openapi.yml
- filename: apexxfintech-sdk-api-openapi.yml
  format: yaml
  label: Apexxfintech SDK API
  slug: apexxfintech-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-sdk-api-openapi.yml
- filename: apexxfintech-server-side-encryption-api-openapi.yml
  format: yaml
  label: Apexxfintech SERVER-SIDE ENCRYPTION API
  slug: apexxfintech-server-side-encryption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-server-side-encryption-api-openapi.yml
- filename: apexxfintech-standalone-services-api-openapi.yml
  format: yaml
  label: Apexxfintech STANDALONE SERVICES API
  slug: apexxfintech-standalone-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-standalone-services-api-openapi.yml
- filename: apexxfintech-transaction-hosted-payment-api-openapi.yml
  format: yaml
  label: Apexxfintech Transaction Hosted Payment API
  slug: apexxfintech-transaction-hosted-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-transaction-hosted-payment-api-openapi.yml
- filename: apexxfintech-transaction-payment-api-openapi.yml
  format: yaml
  label: Apexxfintech Transaction Payment API
  slug: apexxfintech-transaction-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-transaction-payment-api-openapi.yml
- filename: apexxfintech-transaction-update-api-openapi.yml
  format: yaml
  label: Apexxfintech Transaction Update API
  slug: apexxfintech-transaction-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexxfintech/openapi/apexxfintech-transaction-update-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: equityzen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apexx.global
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 09:13:56 2027 GMT
  host: apexx.global
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 03:02:37 2027 GMT
  host: sandbox.apexx.global
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apexxfintech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apexxfintech, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apexxfintech
provider_slug: apexxfintech
slug: apexxfintech-domain-security
source_filename: apexxfintech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: apexx.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 09:13:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.apexx.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 20 03:02:37 2027 GMT\n  hsts: null\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n- domain: apexx.global\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apexxfintech/security/apexxfintech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Orchestration
- Global
---
