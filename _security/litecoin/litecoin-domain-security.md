---
api_specs:
- filename: litecoin-addresses-api-openapi.yml
  format: yaml
  label: Litecoin Addresses API
  slug: litecoin-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-addresses-api-openapi.yml
- filename: litecoin-blockchain-api-openapi.yml
  format: yaml
  label: Litecoin Blockchain API
  slug: litecoin-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-blockchain-api-openapi.yml
- filename: litecoin-blocks-api-openapi.yml
  format: yaml
  label: Litecoin Blocks API
  slug: litecoin-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-blocks-api-openapi.yml
- filename: litecoin-fees-api-openapi.yml
  format: yaml
  label: Litecoin Fees API
  slug: litecoin-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-fees-api-openapi.yml
- filename: litecoin-json-rpc-api-openapi.yml
  format: yaml
  label: Litecoin JSON-RPC API
  slug: litecoin-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-json-rpc-api-openapi.yml
- filename: litecoin-mempool-api-openapi.yml
  format: yaml
  label: Litecoin Mempool API
  slug: litecoin-mempool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-mempool-api-openapi.yml
- filename: litecoin-mining-api-openapi.yml
  format: yaml
  label: Litecoin Mining API
  slug: litecoin-mining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-mining-api-openapi.yml
- filename: litecoin-transactions-api-openapi.yml
  format: yaml
  label: Litecoin Transactions API
  slug: litecoin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-transactions-api-openapi.yml
- filename: litecoin-utxo-api-openapi.yml
  format: yaml
  label: Litecoin UTXO API
  slug: litecoin-utxo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litecoin/openapi/litecoin-utxo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: litecoin.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: litecoinspace.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 00:04:01 2027 GMT
  host: litecoin.org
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
- cert_expires: Feb 12 09:56:32 2027 GMT
  host: litecoinspace.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Litecoin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Litecoin, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Litecoin
provider_slug: litecoin
slug: litecoin-domain-security
source_filename: litecoin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: litecoin.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:04:01 2027 GMT\n  hsts: false\n- host: litecoinspace.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:56:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: litecoin.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: litecoinspace.org\n  dnssec: true\n  dnssec_validated:\
  \ true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/litecoin/security/litecoin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Blockchain
- Litecoin
- LTC
- Payments
- Decentralized Finance
- Block Explorer
- JSON-RPC
---
