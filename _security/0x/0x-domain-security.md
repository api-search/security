---
api_specs:
- filename: 0x-cross-chain-api-openapi.yml
  format: yaml
  label: 0x Cross-Chain API
  slug: 0x-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0x/openapi/0x-cross-chain-api-openapi.yml
- filename: 0x-gasless-api-openapi.yml
  format: yaml
  label: 0x Gasless API
  slug: 0x-gasless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0x/openapi/0x-gasless-api-openapi.yml
- filename: 0x-sources-api-openapi.yml
  format: yaml
  label: 0x Sources API
  slug: 0x-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0x/openapi/0x-sources-api-openapi.yml
- filename: 0x-swap-api-openapi.yml
  format: yaml
  label: 0x Swap API
  slug: 0x-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0x/openapi/0x-swap-api-openapi.yml
- filename: 0x-trade-analytics-api-openapi.yml
  format: yaml
  label: 0x Trade Analytics API
  slug: 0x-trade-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0x/openapi/0x-trade-analytics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org; validationmethods=dns-01,http-01"
  - 0 issuewild "pki.goog; validationmethods=dns-01"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 0x.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: 0x.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 10:56:15 2027 GMT
  host: dashboard.0x.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 10:31:55 2027 GMT
  host: api.0x.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 0x Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 0x, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: 0x
provider_slug: 0x
slug: 0x-domain-security
source_filename: 0x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 0x.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dashboard.0x.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:56:15 2027 GMT\n  hsts: null\n- host: api.0x.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 10:31:55 2027 GMT\n  hsts: false\ndomains:\n- domain: 0x.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org; validationmethods=dns-01,http-01\"\n  - 0 issuewild \"pki.goog; validationmethods=dns-01\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n\
  \  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/0x/security/0x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- DeFi
- DEX Aggregator
- Swap
- Gasless Transactions
- Cross-Chain
- Permit2
- Liquidity
- Trade Analytics
- Web3
- Settlement
- Smart Contracts
---
