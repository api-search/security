---
api_specs:
- filename: biconomy-instructions-api-openapi.yml
  format: yaml
  label: Biconomy Instructions API
  slug: biconomy-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biconomy/openapi/biconomy-instructions-api-openapi.yml
- filename: biconomy-mee-api-openapi.yml
  format: yaml
  label: Biconomy Mee API
  slug: biconomy-mee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biconomy/openapi/biconomy-mee-api-openapi.yml
- filename: biconomy-root-api-openapi.yml
  format: yaml
  label: Biconomy Root API
  slug: biconomy-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biconomy/openapi/biconomy-root-api-openapi.yml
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
  domain: biconomy.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 04:30:11 2027 GMT
  host: www.biconomy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 03:20:56 2027 GMT
  host: docs.biconomy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:56:28 2027 GMT
  host: api.biconomy.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Biconomy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Biconomy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Biconomy
provider_slug: biconomy
slug: biconomy-domain-security
source_filename: biconomy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.biconomy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.biconomy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:20:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.biconomy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:56:28 2027 GMT\n  hsts: null\ndomains:\n- domain: biconomy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/biconomy/security/biconomy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Account Abstraction
- Blockchain
- Bundler
- Cross-Chain
- DeFi
- ERC-4337
- ERC-7579
- ERC-7702
- Ethereum
- Gas Abstraction
- Gasless Transactions
- MEE
- Paymaster
- Smart Accounts
- Smart Sessions
- Wallets
- Web3
- A2A
---
