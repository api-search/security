---
api_specs:
- filename: raydium-farms-api-openapi.yml
  format: yaml
  label: Raydium Farms API
  slug: raydium-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raydium/openapi/raydium-farms-api-openapi.yml
- filename: raydium-main-api-openapi.yml
  format: yaml
  label: Raydium Main API
  slug: raydium-main-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raydium/openapi/raydium-main-api-openapi.yml
- filename: raydium-mint-api-openapi.yml
  format: yaml
  label: Raydium Mint API
  slug: raydium-mint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raydium/openapi/raydium-mint-api-openapi.yml
- filename: raydium-pools-api-openapi.yml
  format: yaml
  label: Raydium Pools API
  slug: raydium-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raydium/openapi/raydium-pools-api-openapi.yml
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
  domain: raydium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 09:00:56 2027 GMT
  host: www.raydium.io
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
- cert_expires: Feb  9 14:06:12 2027 GMT
  host: raydium.io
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
- cert_expires: Feb  9 09:00:56 2027 GMT
  host: api-v3.raydium.io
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
name: Raydium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raydium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Raydium
provider_slug: raydium
slug: raydium-domain-security
source_filename: raydium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.raydium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:00:56 2027 GMT\n  hsts: false\n- host: raydium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:06:12 2027 GMT\n  hsts: false\n- host: api-v3.raydium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:00:56 2027 GMT\n  hsts: false\ndomains:\n- domain: raydium.io\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raydium/security/raydium-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Web3
- Solana
- Decentralized Exchange
- AMM
- Liquidity
- CLMM
- Launchpad
- Open Source
---
