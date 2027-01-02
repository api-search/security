---
api_specs:
- filename: metadao-tickers-api-openapi.yml
  format: yaml
  label: MetaDAO Tickers API
  slug: metadao-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-tickers-api-openapi.yml
- filename: metadao-volume-api-openapi.yml
  format: yaml
  label: MetaDAO Volume API
  slug: metadao-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-volume-api-openapi.yml
- filename: metadao-coingecko-api-openapi.yml
  format: yaml
  label: MetaDAO Coin Gecko API
  slug: metadao-coingecko-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-coingecko-api-openapi.yml
- filename: metadao-coinmarketcap-api-openapi.yml
  format: yaml
  label: MetaDAO Coin Market Cap API
  slug: metadao-coinmarketcap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-coinmarketcap-api-openapi.yml
- filename: metadao-dexscreener-api-openapi.yml
  format: yaml
  label: MetaDAO Dex Screener API
  slug: metadao-dexscreener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-dexscreener-api-openapi.yml
- filename: metadao-health-api-openapi.yml
  format: yaml
  label: MetaDAO Health API
  slug: metadao-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-health-api-openapi.yml
- filename: metadao-launches-api-openapi.yml
  format: yaml
  label: MetaDAO Launches API
  slug: metadao-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-launches-api-openapi.yml
- filename: metadao-market-data-api-openapi.yml
  format: yaml
  label: MetaDAO Market Data API
  slug: metadao-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-market-data-api-openapi.yml
- filename: metadao-meta-api-openapi.yml
  format: yaml
  label: MetaDAO Meta API
  slug: metadao-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-meta-api-openapi.yml
- filename: metadao-supply-api-openapi.yml
  format: yaml
  label: MetaDAO Supply API
  slug: metadao-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadao/openapi/metadao-supply-api-openapi.yml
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
  domain: metadao.fi
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 20 20:10:26 2027 GMT
  host: metadao.fi
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 10:59:29 2027 GMT
  host: api-docs.metadao.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 01:01:57 2027 GMT
  host: market-api.metadao.fi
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
name: MetaDAO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MetaDAO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MetaDAO
provider_slug: metadao
slug: metadao-domain-security
source_filename: metadao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metadao.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:10:26 2027 GMT\n  hsts: null\n- host: api-docs.metadao.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:59:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: market-api.metadao.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:01:57 2027 GMT\n  hsts: false\ndomains:\n- domain: metadao.fi\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metadao/security/metadao-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Crypto Tools
- DeFi
- Solana
- Decentralized Exchange
- Governance
- Market Data
- Futarchy
---
