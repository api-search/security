---
api_specs:
- filename: origin-protocol-account-api-openapi.yml
  format: yaml
  label: Origin Protocol Account API
  slug: origin-protocol-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-account-api-openapi.yml
- filename: origin-protocol-arm-api-openapi.yml
  format: yaml
  label: Origin Protocol Arm API
  slug: origin-protocol-arm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-arm-api-openapi.yml
- filename: origin-protocol-beacon-chain-api-openapi.yml
  format: yaml
  label: Origin Protocol Beacon Chain API
  slug: origin-protocol-beacon-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-beacon-chain-api-openapi.yml
- filename: origin-protocol-cache-api-openapi.yml
  format: yaml
  label: Origin Protocol Cache API
  slug: origin-protocol-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-cache-api-openapi.yml
- filename: origin-protocol-defillama-api-openapi.yml
  format: yaml
  label: Origin Protocol Defillama API
  slug: origin-protocol-defillama-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-defillama-api-openapi.yml
- filename: origin-protocol-dune-api-openapi.yml
  format: yaml
  label: Origin Protocol Dune API
  slug: origin-protocol-dune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-dune-api-openapi.yml
- filename: origin-protocol-hyperliquid-api-openapi.yml
  format: yaml
  label: Origin Protocol Hyperliquid API
  slug: origin-protocol-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-hyperliquid-api-openapi.yml
- filename: origin-protocol-merkl-api-openapi.yml
  format: yaml
  label: Origin Protocol Merkl API
  slug: origin-protocol-merkl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-merkl-api-openapi.yml
- filename: origin-protocol-oeth-api-openapi.yml
  format: yaml
  label: Origin Protocol Oeth API
  slug: origin-protocol-oeth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-oeth-api-openapi.yml
- filename: origin-protocol-ofac-api-openapi.yml
  format: yaml
  label: Origin Protocol Ofac API
  slug: origin-protocol-ofac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-ofac-api-openapi.yml
- filename: origin-protocol-ogn-api-openapi.yml
  format: yaml
  label: Origin Protocol Ogn API
  slug: origin-protocol-ogn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-ogn-api-openapi.yml
- filename: origin-protocol-protocol-api-openapi.yml
  format: yaml
  label: Origin Protocol API
  slug: origin-protocol-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-protocol-api-openapi.yml
- filename: origin-protocol-reports-api-openapi.yml
  format: yaml
  label: Origin Protocol Reports API
  slug: origin-protocol-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-reports-api-openapi.yml
- filename: origin-protocol-strapi-api-openapi.yml
  format: yaml
  label: Origin Protocol Strapi API
  slug: origin-protocol-strapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-strapi-api-openapi.yml
- filename: origin-protocol-supply-api-openapi.yml
  format: yaml
  label: Origin Protocol Supply API
  slug: origin-protocol-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-supply-api-openapi.yml
- filename: origin-protocol-token-api-openapi.yml
  format: yaml
  label: Origin Protocol Token API
  slug: origin-protocol-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-token-api-openapi.yml
- filename: origin-protocol-coin-gecko-api-openapi.yml
  format: yaml
  label: Origin Protocol coin gecko API
  slug: origin-protocol-coin-gecko-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origin-protocol/openapi/origin-protocol-coin-gecko-api-openapi.yml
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
  domain: originprotocol.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 08:30:43 2027 GMT
  host: www.originprotocol.com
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
- cert_expires: Jan 25 15:16:14 2027 GMT
  host: docs.originprotocol.com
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
- cert_expires: Feb 16 08:46:28 2027 GMT
  host: api.originprotocol.com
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
name: Origin Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Origin Protocol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Origin Protocol
provider_slug: origin-protocol
slug: origin-protocol-domain-security
source_filename: origin-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.originprotocol.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:30:43 2027 GMT\n  hsts: false\n- host: docs.originprotocol.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:16:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.originprotocol.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:46:28 2027 GMT\n  hsts: false\ndomains:\n- domain: originprotocol.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/origin-protocol/security/origin-protocol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Analytics
- Ethereum
- Stablecoins
- Liquid Staking
- Yield
- Blockchain
---
