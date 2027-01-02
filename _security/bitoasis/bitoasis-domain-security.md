---
api_specs:
- filename: bitoasis-market-data-api-openapi.yml
  format: yaml
  label: BitOasis Market Data API
  slug: bitoasis-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-market-data-api-openapi.yml
- filename: bitoasis-accounts-api-openapi.yml
  format: yaml
  label: BitOasis Accounts API
  slug: bitoasis-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-accounts-api-openapi.yml
- filename: bitoasis-banks-api-openapi.yml
  format: yaml
  label: BitOasis Banks API
  slug: bitoasis-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-banks-api-openapi.yml
- filename: bitoasis-deposit-api-openapi.yml
  format: yaml
  label: BitOasis Deposit API
  slug: bitoasis-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-deposit-api-openapi.yml
- filename: bitoasis-error-responses-api-openapi.yml
  format: yaml
  label: BitOasis Error responses API
  slug: bitoasis-error-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-error-responses-api-openapi.yml
- filename: bitoasis-order-api-openapi.yml
  format: yaml
  label: BitOasis Order API
  slug: bitoasis-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-order-api-openapi.yml
- filename: bitoasis-withdrawal-api-openapi.yml
  format: yaml
  label: BitOasis Withdrawal API
  slug: bitoasis-withdrawal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-withdrawal-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitoasis.net
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 13:06:17 2027 GMT
  host: bitoasis.net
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
- cert_expires: Jan 17 15:07:58 2027 GMT
  host: api.bitoasis.net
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BitOasis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitOasis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BitOasis
provider_slug: bitoasis
slug: bitoasis-domain-security
source_filename: bitoasis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitoasis.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 13:06:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bitoasis.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:07:58 2027 GMT\n  hsts: null\ndomains:\n- domain: bitoasis.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitoasis/security/bitoasis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Digital Assets
- Bitcoin
- MENA
- Fintech
- MCP
---
