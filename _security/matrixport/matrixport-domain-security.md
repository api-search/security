---
api_specs:
- filename: matrixport-account-api-openapi.yml
  format: yaml
  label: Matrixport Account API
  slug: matrixport-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-account-api-openapi.yml
- filename: matrixport-batch-orders-api-openapi.yml
  format: yaml
  label: Matrixport Batch Orders API
  slug: matrixport-batch-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-batch-orders-api-openapi.yml
- filename: matrixport-block-trade-api-openapi.yml
  format: yaml
  label: Matrixport Block Trade API
  slug: matrixport-block-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-block-trade-api-openapi.yml
- filename: matrixport-market-api-openapi.yml
  format: yaml
  label: Matrixport Market API
  slug: matrixport-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-market-api-openapi.yml
- filename: matrixport-order-api-openapi.yml
  format: yaml
  label: Matrixport Order API
  slug: matrixport-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-order-api-openapi.yml
- filename: matrixport-system-api-openapi.yml
  format: yaml
  label: Matrixport System API
  slug: matrixport-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-system-api-openapi.yml
- filename: matrixport-websocket-api-openapi.yml
  format: yaml
  label: Matrixport WebSocket API
  slug: matrixport-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrixport/openapi/matrixport-websocket-api-openapi.yml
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
  domain: bit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - slack
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: bitexch.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 04:03:51 2027 GMT
  host: www.bit.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.bit.com
  https: false
  https_record:
    present: false
- host: betaapi.bitexch.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Matrixport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Matrixport, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Matrixport
provider_slug: matrixport
slug: matrixport-domain-security
source_filename: matrixport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:03:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.bit.com\n  https_record:\n    present: false\n  https: false\n- host: betaapi.bitexch.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bitexch.dev\n  dnssec: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matrixport/security/matrixport-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Crypto Finance
- Cryptocurrency Exchange
- Trading
- Derivatives
- Options
- Futures
- Perpetuals
- WebSocket
- REST API
- Real-Time
- Fintech
- Digital Assets
- Cryptocurrency
- Institutional
---
