---
api_specs:
- filename: commerce-coinbase-charges-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Charges API
  slug: commerce-coinbase-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-charges-api-openapi.yml
- filename: commerce-coinbase-checkouts-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Checkouts API
  slug: commerce-coinbase-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-checkouts-api-openapi.yml
- filename: commerce-coinbase-events-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Events API
  slug: commerce-coinbase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-events-api-openapi.yml
- filename: commerce-coinbase-webhooks-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Webhooks API
  slug: commerce-coinbase-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-webhooks-api-openapi.yml
- filename: commerce-coinbase-account-management-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Account Management API
  slug: commerce-coinbase-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-account-management-api-openapi.yml
- filename: commerce-coinbase-authentication-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Authentication API
  slug: commerce-coinbase-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-authentication-api-openapi.yml
- filename: commerce-coinbase-combo-books-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Combo Books API
  slug: commerce-coinbase-combo-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-combo-books-api-openapi.yml
- filename: commerce-coinbase-market-data-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Market Data API
  slug: commerce-coinbase-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-market-data-api-openapi.yml
- filename: commerce-coinbase-session-management-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Session Management API
  slug: commerce-coinbase-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-session-management-api-openapi.yml
- filename: commerce-coinbase-subscription-management-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Subscription Management API
  slug: commerce-coinbase-subscription-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-subscription-management-api-openapi.yml
- filename: commerce-coinbase-supporting-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Supporting API
  slug: commerce-coinbase-supporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-supporting-api-openapi.yml
- filename: commerce-coinbase-trading-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Trading API
  slug: commerce-coinbase-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-trading-api-openapi.yml
- filename: commerce-coinbase-wallet-api-openapi.yml
  format: yaml
  label: Coinbase Commerce Wallet API
  slug: commerce-coinbase-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commerce-coinbase/openapi/commerce-coinbase-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@coinbase.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coinbase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  4 11:49:34 2027 GMT
  host: commerce.coinbase.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 11:49:34 2027 GMT
  host: api.commerce.coinbase.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 06:57:46 2027 GMT
  host: business.coinbase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coinbase Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coinbase Commerce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coinbase Commerce
provider_slug: commerce-coinbase
slug: commerce-coinbase-domain-security
source_filename: commerce-coinbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commerce.coinbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:49:34 2027 GMT\n  hsts: null\n- host: api.commerce.coinbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:49:34 2027 GMT\n  hsts: null\n- host: business.coinbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:57:46 2027 GMT\n  hsts: null\ndomains:\n- domain: coinbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@coinbase.com\"\n  - 0 issue \"amazonaws.com\"\n\
  \  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commerce-coinbase/security/commerce-coinbase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Crypto Payments
- Cryptocurrency
- Payment Gateway
- Commerce
- Bitcoin
- Ethereum
- USDC
- Webhook
- Charges
- Checkout
---
