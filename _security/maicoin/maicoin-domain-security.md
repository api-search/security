---
api_specs:
- filename: maicoin-convert-api-openapi.yml
  format: yaml
  label: MaiCoin Convert API
  slug: maicoin-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-convert-api-openapi.yml
- filename: maicoin-order-api-openapi.yml
  format: yaml
  label: MaiCoin Order API
  slug: maicoin-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-order-api-openapi.yml
- filename: maicoin-public-api-openapi.yml
  format: yaml
  label: MaiCoin Public API
  slug: maicoin-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-public-api-openapi.yml
- filename: maicoin-trade-api-openapi.yml
  format: yaml
  label: MaiCoin Trade API
  slug: maicoin-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-trade-api-openapi.yml
- filename: maicoin-transaction-api-openapi.yml
  format: yaml
  label: MaiCoin Transaction API
  slug: maicoin-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-transaction-api-openapi.yml
- filename: maicoin-user-api-openapi.yml
  format: yaml
  label: MaiCoin User API
  slug: maicoin-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-user-api-openapi.yml
- filename: maicoin-wallet-api-openapi.yml
  format: yaml
  label: MaiCoin Wallet API
  slug: maicoin-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maicoin/openapi/maicoin-wallet-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@maicoin.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: maicoin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - notion
  - twilio
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: max.maicoin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 11:08:13 2027 GMT
  host: max-stream.maicoin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 06:40:05 2027 GMT
  host: status-max.maicoin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MaiCoin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MaiCoin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MaiCoin
provider_slug: maicoin
slug: maicoin-domain-security
source_filename: maicoin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: max.maicoin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: max-stream.maicoin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 11:08:13 2027 GMT\n  hsts: null\n- host: status-max.maicoin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:40:05 2027 GMT\n  hsts: null\ndomains:\n- domain: maicoin.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@maicoin.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - notion\n  - twilio\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maicoin/security/maicoin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Digital Assets
- Exchange
- Trading
- Financial Services
- Market Data
- Blockchain
- Taiwan
- WebSocket
- Real-Time
---
