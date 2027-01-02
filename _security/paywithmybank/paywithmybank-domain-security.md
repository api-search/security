---
api_specs:
- filename: paywithmybank-accounts-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) accounts API
  slug: paywithmybank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-accounts-api-openapi.yml
- filename: paywithmybank-countries-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) countries API
  slug: paywithmybank-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-countries-api-openapi.yml
- filename: paywithmybank-customers-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Customers API
  slug: paywithmybank-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-customers-api-openapi.yml
- filename: paywithmybank-identity-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Identity API
  slug: paywithmybank-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-identity-api-openapi.yml
- filename: paywithmybank-networkcheckapi-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Network Check API
  slug: paywithmybank-networkcheckapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-networkcheckapi-api-openapi.yml
- filename: paywithmybank-payments-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Payments API
  slug: paywithmybank-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-payments-api-openapi.yml
- filename: paywithmybank-transactions-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Transactions API
  slug: paywithmybank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-transactions-api-openapi.yml
- filename: paywithmybank-verifycustomer-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Verify Customer API
  slug: paywithmybank-verifycustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-verifycustomer-api-openapi.yml
- filename: paywithmybank-api-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) API
  slug: paywithmybank-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-api-api-openapi.yml
- filename: paywithmybank-account-data-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Account Data API
  slug: paywithmybank-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-account-data-api-openapi.yml
- filename: paywithmybank-dispute-management-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Dispute Management API
  slug: paywithmybank-dispute-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-dispute-management-api-openapi.yml
- filename: paywithmybank-payment-providers-api-openapi.yml
  format: yaml
  label: PayWithMyBank (Trustly) Payment Providers API
  slug: paywithmybank-payment-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paywithmybank/openapi/paywithmybank-payment-providers-api-openapi.yml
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
  domain: trustly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - slack
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trustly.one
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.trustly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 08:15:01 2027 GMT
  host: amer.developers.trustly.com
  hsts: true
  hsts_max_age: 63072000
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
- host: api.trustly.one
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PayWithMyBank (Trustly) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayWithMyBank (Trustly), probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PayWithMyBank (Trustly)
provider_slug: paywithmybank
slug: paywithmybank-domain-security
source_filename: paywithmybank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trustly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: amer.developers.trustly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:15:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trustly.one\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: trustly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: trustly.one\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paywithmybank/security/paywithmybank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Pay by Bank
- Open Banking
- ACH
- Bank Transfers
- Fintech
- Identity Verification
- Webhook
---
