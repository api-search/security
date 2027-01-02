---
api_specs:
- filename: shapeshift-account-api-openapi.yml
  format: yaml
  label: Shapeshift Account API
  slug: shapeshift-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-account-api-openapi.yml
- filename: shapeshift-fees-api-openapi.yml
  format: yaml
  label: Shapeshift Fees API
  slug: shapeshift-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-fees-api-openapi.yml
- filename: shapeshift-gas-api-openapi.yml
  format: yaml
  label: Shapeshift Gas API
  slug: shapeshift-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-gas-api-openapi.yml
- filename: shapeshift-info-api-openapi.yml
  format: yaml
  label: Shapeshift Info API
  slug: shapeshift-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-info-api-openapi.yml
- filename: shapeshift-jsonrpc-api-openapi.yml
  format: yaml
  label: Shapeshift Jsonrpc API
  slug: shapeshift-jsonrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-jsonrpc-api-openapi.yml
- filename: shapeshift-send-api-openapi.yml
  format: yaml
  label: Shapeshift Send API
  slug: shapeshift-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-send-api-openapi.yml
- filename: shapeshift-token-api-openapi.yml
  format: yaml
  label: Shapeshift Token API
  slug: shapeshift-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-token-api-openapi.yml
- filename: shapeshift-tx-api-openapi.yml
  format: yaml
  label: Shapeshift Tx API
  slug: shapeshift-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeshift/openapi/shapeshift-tx-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shapeshift.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:14:09 2027 GMT
  host: shapeshift.com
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
- cert_expires: Feb 19 23:14:09 2027 GMT
  host: api.ethereum.shapeshift.com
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
- cert_expires: Feb 19 23:14:09 2027 GMT
  host: api.bitcoin.shapeshift.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shapeshift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shapeshift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Shapeshift
provider_slug: shapeshift
slug: shapeshift-domain-security
source_filename: shapeshift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shapeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:14:09 2027 GMT\n  hsts: false\n- host: api.ethereum.shapeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:14:09 2027 GMT\n  hsts: false\n- host: api.bitcoin.shapeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:14:09 2027 GMT\n  hsts: false\ndomains:\n- domain: shapeshift.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shapeshift/security/shapeshift-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Bitcoin
- Ethereum
- Web3
- DeFi
- Wallets
- Trading
- Multi-Chain
---
