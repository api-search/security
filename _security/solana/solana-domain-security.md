---
api_specs:
- filename: solana-accounts-api-openapi.yml
  format: yaml
  label: Solana Accounts API
  slug: solana-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-accounts-api-openapi.yml
- filename: solana-blocks-api-openapi.yml
  format: yaml
  label: Solana Blocks API
  slug: solana-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-blocks-api-openapi.yml
- filename: solana-cluster-api-openapi.yml
  format: yaml
  label: Solana Cluster API
  slug: solana-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-cluster-api-openapi.yml
- filename: solana-economics-api-openapi.yml
  format: yaml
  label: Solana Economics API
  slug: solana-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-economics-api-openapi.yml
- filename: solana-tokens-api-openapi.yml
  format: yaml
  label: Solana Tokens API
  slug: solana-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-tokens-api-openapi.yml
- filename: solana-transactions-api-openapi.yml
  format: yaml
  label: Solana Transactions API
  slug: solana-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: solana.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 01:55:29 2027 GMT
  host: solana.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api.mainnet.solana.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: api.devnet.solana.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Solana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solana, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Solana
provider_slug: solana
slug: solana-domain-security
source_filename: solana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:55:29 2027 GMT\n  hsts: null\n- host: api.mainnet.solana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.devnet.solana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: solana.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solana/security/solana-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Solana
- Blockchain
- Cryptocurrency
- Web3
- DeFi
- Transaction
- Tokens
---
