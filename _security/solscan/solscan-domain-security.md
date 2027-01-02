---
api_specs:
- filename: solscan-account-api-openapi.yml
  format: yaml
  label: Solscan Account API
  slug: solscan-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-account-api-openapi.yml
- filename: solscan-block-api-openapi.yml
  format: yaml
  label: Solscan Block API
  slug: solscan-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-block-api-openapi.yml
- filename: solscan-nft-api-openapi.yml
  format: yaml
  label: Solscan NFT API
  slug: solscan-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-nft-api-openapi.yml
- filename: solscan-token-api-openapi.yml
  format: yaml
  label: Solscan Token API
  slug: solscan-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-token-api-openapi.yml
- filename: solscan-transaction-api-openapi.yml
  format: yaml
  label: Solscan Transaction API
  slug: solscan-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-transaction-api-openapi.yml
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
  domain: solscan.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  5 18:10:01 2027 GMT
  host: solscan.io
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
- cert_expires: Feb 24 11:48:11 2027 GMT
  host: docs.solscan.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  5 18:10:01 2027 GMT
  host: public-api.solscan.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Solscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solscan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Solscan
provider_slug: solscan
slug: solscan-domain-security
source_filename: solscan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:01 2027 GMT\n  hsts: false\n- host: docs.solscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:48:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.solscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:01 2027 GMT\n  hsts: false\ndomains:\n- domain: solscan.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solscan/security/solscan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- Solana
- Explorer
- Onchain
- Tokens
- NFT
---
