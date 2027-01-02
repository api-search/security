---
api_specs:
- filename: exactly-erc-4626-api-openapi.yml
  format: yaml
  label: Exactly Protocol ERC-4626 API
  slug: exactly-erc-4626-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-erc-4626-api-openapi.yml
- filename: exactly-fixed-rate-api-openapi.yml
  format: yaml
  label: Exactly Protocol Fixed Rate API
  slug: exactly-fixed-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-fixed-rate-api-openapi.yml
- filename: exactly-liquidations-api-openapi.yml
  format: yaml
  label: Exactly Protocol Liquidations API
  slug: exactly-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-liquidations-api-openapi.yml
- filename: exactly-liquidity-api-openapi.yml
  format: yaml
  label: Exactly Protocol Liquidity API
  slug: exactly-liquidity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-liquidity-api-openapi.yml
- filename: exactly-market-management-api-openapi.yml
  format: yaml
  label: Exactly Protocol Market Management API
  slug: exactly-market-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-market-management-api-openapi.yml
- filename: exactly-market-state-api-openapi.yml
  format: yaml
  label: Exactly Protocol Market State API
  slug: exactly-market-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-market-state-api-openapi.yml
- filename: exactly-markets-api-openapi.yml
  format: yaml
  label: Exactly Protocol Markets API
  slug: exactly-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-markets-api-openapi.yml
- filename: exactly-previewer-api-openapi.yml
  format: yaml
  label: Exactly Protocol Previewer API
  slug: exactly-previewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-previewer-api-openapi.yml
- filename: exactly-reward-configuration-api-openapi.yml
  format: yaml
  label: Exactly Protocol Reward Configuration API
  slug: exactly-reward-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-reward-configuration-api-openapi.yml
- filename: exactly-rewards-claims-api-openapi.yml
  format: yaml
  label: Exactly Protocol Rewards Claims API
  slug: exactly-rewards-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-rewards-claims-api-openapi.yml
- filename: exactly-rewards-query-api-openapi.yml
  format: yaml
  label: Exactly Protocol Rewards Query API
  slug: exactly-rewards-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-rewards-query-api-openapi.yml
- filename: exactly-variable-rate-api-openapi.yml
  format: yaml
  label: Exactly Protocol Variable Rate API
  slug: exactly-variable-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly/openapi/exactly-variable-rate-api-openapi.yml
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
  domain: exact.ly
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb  8 13:57:39 2027 GMT
  host: exact.ly
  hsts: true
  hsts_max_age: 0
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
- cert_expires: Feb 26 09:13:10 2027 GMT
  host: docs.exact.ly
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
- cert_expires: Feb 16 21:27:20 2027 GMT
  host: app.exact.ly
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Exactly Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exactly Protocol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Exactly Protocol
provider_slug: exactly
slug: exactly-domain-security
source_filename: exactly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exact.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:57:39 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: docs.exact.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:13:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.exact.ly\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:27:20 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: exact.ly\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exactly/security/exactly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Lending
- Borrowing
- Fixed Rate
- Variable Rate
- Ethereum
- Optimism
- Base
- ERC-4626
- Credit Markets
---
