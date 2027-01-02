---
api_specs:
- filename: footprint-chain-api-openapi.yml
  format: yaml
  label: Footprint Analytics Chain API
  slug: footprint-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-chain-api-openapi.yml
- filename: footprint-defi-api-openapi.yml
  format: yaml
  label: Footprint Analytics DeFi API
  slug: footprint-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-defi-api-openapi.yml
- filename: footprint-events-api-openapi.yml
  format: yaml
  label: Footprint Analytics Events API
  slug: footprint-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-events-api-openapi.yml
- filename: footprint-gamefi-api-openapi.yml
  format: yaml
  label: Footprint Analytics GameFi API
  slug: footprint-gamefi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-gamefi-api-openapi.yml
- filename: footprint-nft-api-openapi.yml
  format: yaml
  label: Footprint Analytics NFT API
  slug: footprint-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-nft-api-openapi.yml
- filename: footprint-query-api-openapi.yml
  format: yaml
  label: Footprint Analytics Query API
  slug: footprint-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-query-api-openapi.yml
- filename: footprint-token-api-openapi.yml
  format: yaml
  label: Footprint Analytics Token API
  slug: footprint-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-token-api-openapi.yml
- filename: footprint-wallet-api-openapi.yml
  format: yaml
  label: Footprint Analytics Wallet API
  slug: footprint-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footprint/openapi/footprint-wallet-api-openapi.yml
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
  domain: footprint.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  5 20:03:46 2027 GMT
  host: www.footprint.network
  hsts: null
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
- host: api.footprint.network
  https: false
  https_record:
    present: false
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: fp-api.readme.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Footprint Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Footprint Analytics, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Footprint Analytics
provider_slug: footprint
slug: footprint-domain-security
source_filename: footprint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.footprint.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:03:46 2027 GMT\n  hsts: null\n- host: api.footprint.network\n  https_record:\n    present: false\n  https: false\n- host: fp-api.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: footprint.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/footprint/security/footprint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- DeFi
- NFT
- Game FI
- Token Analytics
- On-Chain Data
- Web3
- Cryptocurrency
---
