---
api_specs:
- filename: zenledger-authentication-api-openapi.yml
  format: yaml
  label: ZenLedger Authentication API
  slug: zenledger-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-authentication-api-openapi.yml
- filename: zenledger-companies-api-openapi.yml
  format: yaml
  label: ZenLedger Companies API
  slug: zenledger-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-companies-api-openapi.yml
- filename: zenledger-holdings-api-openapi.yml
  format: yaml
  label: ZenLedger Holdings API
  slug: zenledger-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-holdings-api-openapi.yml
- filename: zenledger-imports-api-openapi.yml
  format: yaml
  label: ZenLedger Imports API
  slug: zenledger-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-imports-api-openapi.yml
- filename: zenledger-polymarkets-api-openapi.yml
  format: yaml
  label: ZenLedger Polymarkets API
  slug: zenledger-polymarkets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-polymarkets-api-openapi.yml
- filename: zenledger-portfolios-api-openapi.yml
  format: yaml
  label: ZenLedger Portfolios API
  slug: zenledger-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-portfolios-api-openapi.yml
- filename: zenledger-supported-chains-api-openapi.yml
  format: yaml
  label: ZenLedger Supported Chains API
  slug: zenledger-supported-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-supported-chains-api-openapi.yml
- filename: zenledger-supported-currencies-api-openapi.yml
  format: yaml
  label: ZenLedger Supported Currencies API
  slug: zenledger-supported-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-supported-currencies-api-openapi.yml
- filename: zenledger-supported-exchanges-and-wallets-api-openapi.yml
  format: yaml
  label: ZenLedger Supported Exchanges and Wallets API
  slug: zenledger-supported-exchanges-and-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-supported-exchanges-and-wallets-api-openapi.yml
- filename: zenledger-taxes-api-openapi.yml
  format: yaml
  label: ZenLedger Taxes API
  slug: zenledger-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-taxes-api-openapi.yml
- filename: zenledger-transactions-api-openapi.yml
  format: yaml
  label: ZenLedger Transactions API
  slug: zenledger-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-transactions-api-openapi.yml
- filename: zenledger-users-api-openapi.yml
  format: yaml
  label: ZenLedger Users API
  slug: zenledger-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-users-api-openapi.yml
- filename: zenledger-wallet-screening-api-openapi.yml
  format: yaml
  label: ZenLedger Wallet Screening API
  slug: zenledger-wallet-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenledger/openapi/zenledger-wallet-screening-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zenledger.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Mar  1 23:43:54 2027 GMT
  host: zenledger.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 01:20:04 2027 GMT
  host: docs.zenledger.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:12:44 2027 GMT
  host: api.zenledger.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZenLedger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenLedger, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ZenLedger
provider_slug: zenledger
slug: zenledger-domain-security
source_filename: zenledger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenledger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:43:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.zenledger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:20:04 2027 GMT\n  hsts: false\n- host: api.zenledger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:12:44 2027 GMT\n  hsts: null\ndomains:\n- domain: zenledger.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\
  \n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenledger/security/zenledger-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Crypto Tax
- Digital Assets
- Tax Compliance
- Blockchain Analytics
- RegTech
- Accounting
- Sanctions Screening
- Financial Services
- Portfolio Aggregation
- Cryptocurrency
---
