---
api_specs:
- filename: tether-api-keys-api-openapi.yml
  format: yaml
  label: Tether API Keys API
  slug: tether-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-api-keys-api-openapi.yml
- filename: tether-chains-api-openapi.yml
  format: yaml
  label: Tether Chains API
  slug: tether-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-chains-api-openapi.yml
- filename: tether-health-api-openapi.yml
  format: yaml
  label: Tether Health API
  slug: tether-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-health-api-openapi.yml
- filename: tether-token-balances-api-openapi.yml
  format: yaml
  label: Tether Token Balances API
  slug: tether-token-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-token-balances-api-openapi.yml
- filename: tether-token-transfers-api-openapi.yml
  format: yaml
  label: Tether Token Transfers API
  slug: tether-token-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-token-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tether.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 17 16:46:40 2027 GMT
  host: tether.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:59:28 2027 GMT
  host: docs.wdk.tether.io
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
- cert_expires: Feb 17 16:46:40 2027 GMT
  host: wdk-api.tether.io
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
name: Tether Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tether, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tether
provider_slug: tether
slug: tether-domain-security
source_filename: tether-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tether.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:46:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.wdk.tether.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:59:28 2027 GMT\n  hsts: false\n- host: wdk-api.tether.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:46:40 2027 GMT\n  hsts: null\ndomains:\n- domain: tether.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n\
  \  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tether/security/tether-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Stablecoins
- Cryptocurrency
- Blockchain
- Wallets
- Digital Assets
- Payments
- Self-Custody
- Multi-Chain
- Agents
- MCP
- Open Source
- Stablecoin Issuance
---
