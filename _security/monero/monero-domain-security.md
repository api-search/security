---
api_specs:
- filename: monero-blockchain-api-openapi.yml
  format: yaml
  label: Monero Blockchain API
  slug: monero-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-blockchain-api-openapi.yml
- filename: monero-json-rpc-api-openapi.yml
  format: yaml
  label: Monero JSON-RPC API
  slug: monero-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-json-rpc-api-openapi.yml
- filename: monero-mining-api-openapi.yml
  format: yaml
  label: Monero Mining API
  slug: monero-mining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-mining-api-openapi.yml
- filename: monero-network-api-openapi.yml
  format: yaml
  label: Monero Network API
  slug: monero-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-network-api-openapi.yml
- filename: monero-node-info-api-openapi.yml
  format: yaml
  label: Monero Node Info API
  slug: monero-node-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-node-info-api-openapi.yml
- filename: monero-outputs-api-openapi.yml
  format: yaml
  label: Monero Outputs API
  slug: monero-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-outputs-api-openapi.yml
- filename: monero-transaction-pool-api-openapi.yml
  format: yaml
  label: Monero Transaction Pool API
  slug: monero-transaction-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-transaction-pool-api-openapi.yml
- filename: monero-transactions-api-openapi.yml
  format: yaml
  label: Monero Transactions API
  slug: monero-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monero/openapi/monero-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getmonero.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 29 09:12:41 2027 GMT
  host: www.getmonero.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 20:16:38 2027 GMT
  host: docs.getmonero.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Monero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monero, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Monero
provider_slug: monero
slug: monero-domain-security
source_filename: monero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getmonero.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 09:12:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.getmonero.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:16:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getmonero.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monero/security/monero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Cryptocurrency
- Privacy
- Blockchain
- JSON-RPC
- Wallets
- Mining
- Transaction
---
