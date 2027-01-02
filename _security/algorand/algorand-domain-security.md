---
api_specs:
- filename: algorand-common-api-openapi.yml
  format: yaml
  label: Algorand Common API
  slug: algorand-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-common-api-openapi.yml
- filename: algorand-key-api-openapi.yml
  format: yaml
  label: Algorand Key API
  slug: algorand-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-key-api-openapi.yml
- filename: algorand-lookup-api-openapi.yml
  format: yaml
  label: Algorand Lookup API
  slug: algorand-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-lookup-api-openapi.yml
- filename: algorand-master-key-api-openapi.yml
  format: yaml
  label: Algorand Master Key API
  slug: algorand-master-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-master-key-api-openapi.yml
- filename: algorand-multisig-api-openapi.yml
  format: yaml
  label: Algorand Multisig API
  slug: algorand-multisig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-multisig-api-openapi.yml
- filename: algorand-private-api-openapi.yml
  format: yaml
  label: Algorand Private API
  slug: algorand-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-private-api-openapi.yml
- filename: algorand-program-api-openapi.yml
  format: yaml
  label: Algorand Program API
  slug: algorand-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-program-api-openapi.yml
- filename: algorand-public-api-openapi.yml
  format: yaml
  label: Algorand Public API
  slug: algorand-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-public-api-openapi.yml
- filename: algorand-search-api-openapi.yml
  format: yaml
  label: Algorand Search API
  slug: algorand-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-search-api-openapi.yml
- filename: algorand-swagger-json-api-openapi.yml
  format: yaml
  label: Algorand Swagger.json API
  slug: algorand-swagger-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-swagger-json-api-openapi.yml
- filename: algorand-transaction-api-openapi.yml
  format: yaml
  label: Algorand Transaction API
  slug: algorand-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-transaction-api-openapi.yml
- filename: algorand-versions-api-openapi.yml
  format: yaml
  label: Algorand Versions API
  slug: algorand-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-versions-api-openapi.yml
- filename: algorand-wallet-api-openapi.yml
  format: yaml
  label: Algorand Wallet API
  slug: algorand-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-wallet-api-openapi.yml
- filename: algorand-wallets-api-openapi.yml
  format: yaml
  label: Algorand Wallets API
  slug: algorand-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorand/openapi/algorand-wallets-api-openapi.yml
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
  domain: algorand.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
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
  domain: nodely.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 12:16:35 2027 GMT
  host: algorand.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 04:28:48 2027 GMT
  host: dev.algorand.co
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
- cert_expires: Mar 10 04:23:14 2027 GMT
  host: mainnet-api.4160.nodely.dev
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
name: Algorand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Algorand, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Algorand
provider_slug: algorand
slug: algorand-domain-security
source_filename: algorand-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: algorand.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:16:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.algorand.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:28:48 2027 GMT\n  hsts: false\n- host: mainnet-api.4160.nodely.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:23:14 2027 GMT\n  hsts: false\ndomains:\n- domain: algorand.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nodely.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/algorand/security/algorand-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Cryptocurrency
- Proof of Stake
- DeFi
- Smart Contracts
---
