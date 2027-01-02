---
api_specs:
- filename: wazirx-account-api-openapi.yml
  format: yaml
  label: WazirX Account API
  slug: wazirx-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-account-api-openapi.yml
- filename: wazirx-general-api-openapi.yml
  format: yaml
  label: WazirX General API
  slug: wazirx-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-general-api-openapi.yml
- filename: wazirx-market-data-api-openapi.yml
  format: yaml
  label: WazirX Market Data API
  slug: wazirx-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-market-data-api-openapi.yml
- filename: wazirx-sub-account-api-openapi.yml
  format: yaml
  label: WazirX Sub-Account API
  slug: wazirx-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-sub-account-api-openapi.yml
- filename: wazirx-trading-api-openapi.yml
  format: yaml
  label: WazirX Trading API
  slug: wazirx-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-trading-api-openapi.yml
- filename: wazirx-wallet-api-openapi.yml
  format: yaml
  label: WazirX Wallet API
  slug: wazirx-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-wallet-api-openapi.yml
- filename: wazirx-websocket-api-openapi.yml
  format: yaml
  label: WazirX WebSocket API
  slug: wazirx-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wazirx/openapi/wazirx-websocket-api-openapi.yml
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
  domain: wazirx.com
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
  - facebook
  - google
hosts:
- cert_expires: Feb 10 04:06:26 2027 GMT
  host: wazirx.com
  hsts: false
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
- cert_expires: Feb  1 20:12:19 2027 GMT
  host: docs.wazirx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: stream.wazirx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WazirX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WazirX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WazirX
provider_slug: wazirx
slug: wazirx-domain-security
source_filename: wazirx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wazirx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:06:26 2027 GMT\n  hsts: false\n- host: docs.wazirx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:12:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: stream.wazirx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wazirx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wazirx/security/wazirx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Exchange
- Trading
- INR
- India
- Bitcoin
- WebSocket
- Market Data
---
