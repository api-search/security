---
api_specs:
- filename: aelf-inc-admin-api-openapi.yml
  format: yaml
  label: Aelf Admin API
  slug: aelf-inc-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-admin-api-openapi.yml
- filename: aelf-inc-approvals-api-openapi.yml
  format: yaml
  label: Aelf Approvals API
  slug: aelf-inc-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-approvals-api-openapi.yml
- filename: aelf-inc-balances-api-openapi.yml
  format: yaml
  label: Aelf Balances API
  slug: aelf-inc-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-balances-api-openapi.yml
- filename: aelf-inc-blockchain-api-openapi.yml
  format: yaml
  label: Aelf Block Chain API
  slug: aelf-inc-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-blockchain-api-openapi.yml
- filename: aelf-inc-chains-api-openapi.yml
  format: yaml
  label: Aelf Chains API
  slug: aelf-inc-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-chains-api-openapi.yml
- filename: aelf-inc-chainstatus-api-openapi.yml
  format: yaml
  label: Aelf Chain Status API
  slug: aelf-inc-chainstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-chainstatus-api-openapi.yml
- filename: aelf-inc-contractfiledescriptorset-api-openapi.yml
  format: yaml
  label: Aelf Contract File Descriptor Set API
  slug: aelf-inc-contractfiledescriptorset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-contractfiledescriptorset-api-openapi.yml
- filename: aelf-inc-explorer-api-openapi.yml
  format: yaml
  label: Aelf Explorer API
  slug: aelf-inc-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-explorer-api-openapi.yml
- filename: aelf-inc-health-api-openapi.yml
  format: yaml
  label: Aelf Health API
  slug: aelf-inc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-health-api-openapi.yml
- filename: aelf-inc-net-api-openapi.yml
  format: yaml
  label: Aelf Net API
  slug: aelf-inc-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-net-api-openapi.yml
- filename: aelf-inc-taskqueuestatus-api-openapi.yml
  format: yaml
  label: Aelf Task Queue Status API
  slug: aelf-inc-taskqueuestatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-taskqueuestatus-api-openapi.yml
- filename: aelf-inc-transaction-api-openapi.yml
  format: yaml
  label: Aelf Transaction API
  slug: aelf-inc-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-transaction-api-openapi.yml
- filename: aelf-inc-transactionresult-api-openapi.yml
  format: yaml
  label: Aelf Transaction Result API
  slug: aelf-inc-transactionresult-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-transactionresult-api-openapi.yml
- filename: aelf-inc-transactions-api-openapi.yml
  format: yaml
  label: Aelf Transactions API
  slug: aelf-inc-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-transactions-api-openapi.yml
- filename: aelf-inc-transfers-api-openapi.yml
  format: yaml
  label: Aelf Transfers API
  slug: aelf-inc-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-transfers-api-openapi.yml
- filename: aelf-inc-wallets-api-openapi.yml
  format: yaml
  label: Aelf Wallets API
  slug: aelf-inc-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aelf-inc/openapi/aelf-inc-wallets-api-openapi.yml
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
  domain: aelf.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aelf.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 19:14:35 2027 GMT
  host: aelf.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 19:14:35 2027 GMT
  host: docs.aelf.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 17:13:25 2027 GMT
  host: aelf-public-node.aelf.io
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
name: Aelf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aelf, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aelf
provider_slug: aelf-inc
slug: aelf-inc-domain-security
source_filename: aelf-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aelf.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:14:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.aelf.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:14:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: aelf-public-node.aelf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:13:25 2027 GMT\n  hsts: null\ndomains:\n- domain: aelf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aelf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aelf-inc/security/aelf-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Layer 1
- Web3
- Smart Contracts
- Cross-Chain
- Developer Tools
- Protobuf
- Agent Skills
- Cryptocurrency
---
