---
api_specs:
- filename: hegic-accounts-api-openapi.yml
  format: yaml
  label: Hegic Accounts API
  slug: hegic-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-accounts-api-openapi.yml
- filename: hegic-contracts-api-openapi.yml
  format: yaml
  label: Hegic Contracts API
  slug: hegic-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-contracts-api-openapi.yml
- filename: hegic-fees-api-openapi.yml
  format: yaml
  label: Hegic Fees API
  slug: hegic-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-fees-api-openapi.yml
- filename: hegic-options-api-openapi.yml
  format: yaml
  label: Hegic Options API
  slug: hegic-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-options-api-openapi.yml
- filename: hegic-prices-api-openapi.yml
  format: yaml
  label: Hegic Prices API
  slug: hegic-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-prices-api-openapi.yml
- filename: hegic-tokens-api-openapi.yml
  format: yaml
  label: Hegic Tokens API
  slug: hegic-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-tokens-api-openapi.yml
- filename: hegic-tvl-api-openapi.yml
  format: yaml
  label: Hegic TVL API
  slug: hegic-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hegic/openapi/hegic-tvl-api-openapi.yml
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
  domain: hegic.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arbiscan.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 04:30:47 2027 GMT
  host: www.hegic.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:14:39 2027 GMT
  host: arbiscan.io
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
- cert_expires: Feb 19 10:14:39 2027 GMT
  host: api.arbiscan.io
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
name: Hegic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hegic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hegic
provider_slug: hegic
slug: hegic-domain-security
source_filename: hegic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hegic.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 04:30:47 2027 GMT\n  hsts: false\n- host: arbiscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:14:39 2027 GMT\n  hsts: false\n- host: api.arbiscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:14:39 2027 GMT\n  hsts: false\ndomains:\n- domain: hegic.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arbiscan.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hegic/security/hegic-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- DeFi
- Options Trading
- Onchain
- Arbitrum
- Ethereum
- Liquidity Pools
- AMM
- Derivatives
- Web3
---
