---
api_specs:
- filename: synthetix-escrowed-balance-api-openapi.yml
  format: yaml
  label: Synthetix Escrowed Balance API
  slug: synthetix-escrowed-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-escrowed-balance-api-openapi.yml
- filename: synthetix-health-check-api-openapi.yml
  format: yaml
  label: Synthetix Health Check API
  slug: synthetix-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-health-check-api-openapi.yml
- filename: synthetix-staking-api-openapi.yml
  format: yaml
  label: Synthetix Staking API
  slug: synthetix-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-staking-api-openapi.yml
- filename: synthetix-stats-api-openapi.yml
  format: yaml
  label: Synthetix Stats API
  slug: synthetix-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-stats-api-openapi.yml
- filename: synthetix-supply-api-openapi.yml
  format: yaml
  label: Synthetix Supply API
  slug: synthetix-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-supply-api-openapi.yml
- filename: synthetix-vested-balance-api-openapi.yml
  format: yaml
  label: Synthetix Vested Balance API
  slug: synthetix-vested-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-vested-balance-api-openapi.yml
- filename: synthetix-arbitrum-api-openapi.yml
  format: yaml
  label: Synthetix Arbitrum API
  slug: synthetix-arbitrum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-arbitrum-api-openapi.yml
- filename: synthetix-base-api-openapi.yml
  format: yaml
  label: Synthetix Base API
  slug: synthetix-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-base-api-openapi.yml
- filename: synthetix-mainnet-api-openapi.yml
  format: yaml
  label: Synthetix Mainnet API
  slug: synthetix-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-mainnet-api-openapi.yml
- filename: synthetix-optimism-api-openapi.yml
  format: yaml
  label: Synthetix Optimism API
  slug: synthetix-optimism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-optimism-api-openapi.yml
- filename: synthetix-top-asset-api-openapi.yml
  format: yaml
  label: Synthetix Top Asset API
  slug: synthetix-top-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-top-asset-api-openapi.yml
- filename: synthetix-tvl-api-openapi.yml
  format: yaml
  label: Synthetix Tvl API
  slug: synthetix-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-tvl-api-openapi.yml
- filename: synthetix-tvl420-api-openapi.yml
  format: yaml
  label: Synthetix Tvl420 API
  slug: synthetix-tvl420-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetix/openapi/synthetix-tvl420-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:services@snxdao.io"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: synthetix.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Feb  3 19:41:51 2027 GMT
  host: www.synthetix.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 09:29:17 2027 GMT
  host: developers.synthetix.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: papi.synthetix.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Synthetix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synthetix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Synthetix
provider_slug: synthetix
slug: synthetix-domain-security
source_filename: synthetix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synthetix.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:41:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.synthetix.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:29:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: papi.synthetix.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: synthetix.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:services@snxdao.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synthetix/security/synthetix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Derivatives
- Perpetuals
- Synthetic Assets
- Liquidity Protocol
- Blockchain
- Ethereum
- Optimism
- Base
- Trading
---
