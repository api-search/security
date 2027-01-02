---
api_specs:
- filename: kyber-network-general-api-openapi.yml
  format: yaml
  label: Kyber Network General API
  slug: kyber-network-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyber-network/openapi/kyber-network-general-api-openapi.yml
- filename: kyber-network-maker-api-openapi.yml
  format: yaml
  label: Kyber Network Maker API
  slug: kyber-network-maker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyber-network/openapi/kyber-network-maker-api-openapi.yml
- filename: kyber-network-service-api-openapi.yml
  format: yaml
  label: Kyber Network Service API
  slug: kyber-network-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyber-network/openapi/kyber-network-service-api-openapi.yml
- filename: kyber-network-swap-api-openapi.yml
  format: yaml
  label: Kyber Network Swap API
  slug: kyber-network-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyber-network/openapi/kyber-network-swap-api-openapi.yml
- filename: kyber-network-taker-api-openapi.yml
  format: yaml
  label: Kyber Network Taker API
  slug: kyber-network-taker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyber-network/openapi/kyber-network-taker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kyber.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kyberswap.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 03:54:01 2027 GMT
  host: kyber.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 10:54:53 2027 GMT
  host: docs.kyberswap.com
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
- cert_expires: Feb 13 07:29:26 2027 GMT
  host: limit-order.kyberswap.com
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
name: Kyber Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kyber Network, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Kyber Network
provider_slug: kyber-network
slug: kyber-network-domain-security
source_filename: kyber-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kyber.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:54:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kyberswap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:54:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: limit-order.kyberswap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:29:26 2027 GMT\n  hsts: null\ndomains:\n- domain: kyber.network\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kyberswap.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kyber-network/security/kyber-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Blockchain
- Decentralized Exchange
- Token Swap
- Liquidity
- Trading
- Web3
- Ethereum
---
