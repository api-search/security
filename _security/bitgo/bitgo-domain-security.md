---
api_specs:
- filename: bitgo-addresses-api-openapi.yml
  format: yaml
  label: BitGo Addresses API
  slug: bitgo-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-addresses-api-openapi.yml
- filename: bitgo-enterprise-api-openapi.yml
  format: yaml
  label: BitGo Enterprise API
  slug: bitgo-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-enterprise-api-openapi.yml
- filename: bitgo-keychains-api-openapi.yml
  format: yaml
  label: BitGo Keychains API
  slug: bitgo-keychains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-keychains-api-openapi.yml
- filename: bitgo-policies-api-openapi.yml
  format: yaml
  label: BitGo Policies API
  slug: bitgo-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-policies-api-openapi.yml
- filename: bitgo-staking-api-openapi.yml
  format: yaml
  label: BitGo Staking API
  slug: bitgo-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-staking-api-openapi.yml
- filename: bitgo-trading-api-openapi.yml
  format: yaml
  label: BitGo Trading API
  slug: bitgo-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-trading-api-openapi.yml
- filename: bitgo-transactions-api-openapi.yml
  format: yaml
  label: BitGo Transactions API
  slug: bitgo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-transactions-api-openapi.yml
- filename: bitgo-transfers-api-openapi.yml
  format: yaml
  label: BitGo Transfers API
  slug: bitgo-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-transfers-api-openapi.yml
- filename: bitgo-user-api-openapi.yml
  format: yaml
  label: BitGo User API
  slug: bitgo-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-user-api-openapi.yml
- filename: bitgo-wallets-api-openapi.yml
  format: yaml
  label: BitGo Wallets API
  slug: bitgo-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-wallets-api-openapi.yml
- filename: bitgo-webhooks-api-openapi.yml
  format: yaml
  label: BitGo Webhooks API
  slug: bitgo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitgo/openapi/bitgo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bitgo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - dropbox
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 14 05:52:28 2027 GMT
  host: www.bitgo.com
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
- cert_expires: Feb 14 05:52:28 2027 GMT
  host: developers.bitgo.com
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
- cert_expires: Feb 14 05:52:28 2027 GMT
  host: app.bitgo.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BitGo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitGo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BitGo
provider_slug: bitgo
slug: bitgo-domain-security
source_filename: bitgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bitgo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:52:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.bitgo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:52:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.bitgo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:52:28 2027 GMT\n  hsts: null\ndomains:\n- domain: bitgo.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitgo/security/bitgo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Assets
- Custody
- Wallets
- Blockchain
- Cryptocurrency
- Staking
- Settlement
---
