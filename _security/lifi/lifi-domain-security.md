---
api_specs:
- filename: lifi-advanced-api-openapi.yml
  format: yaml
  label: LI.FI Advanced API
  slug: lifi-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-advanced-api-openapi.yml
- filename: lifi-analytics-api-openapi.yml
  format: yaml
  label: LI.FI Analytics API
  slug: lifi-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-analytics-api-openapi.yml
- filename: lifi-chains-api-openapi.yml
  format: yaml
  label: LI.FI Chains API
  slug: lifi-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-chains-api-openapi.yml
- filename: lifi-connections-api-openapi.yml
  format: yaml
  label: LI.FI Connections API
  slug: lifi-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-connections-api-openapi.yml
- filename: lifi-earn-chains-api-openapi.yml
  format: yaml
  label: LI.FI Earn Chains API
  slug: lifi-earn-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-earn-chains-api-openapi.yml
- filename: lifi-earn-portfolio-api-openapi.yml
  format: yaml
  label: LI.FI Earn Portfolio API
  slug: lifi-earn-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-earn-portfolio-api-openapi.yml
- filename: lifi-earn-protocols-api-openapi.yml
  format: yaml
  label: LI.FI Earn Protocols API
  slug: lifi-earn-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-earn-protocols-api-openapi.yml
- filename: lifi-earn-vaults-api-openapi.yml
  format: yaml
  label: LI.FI Earn Vaults API
  slug: lifi-earn-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-earn-vaults-api-openapi.yml
- filename: lifi-gas-api-openapi.yml
  format: yaml
  label: LI.FI Gas API
  slug: lifi-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-gas-api-openapi.yml
- filename: lifi-integrators-api-openapi.yml
  format: yaml
  label: LI.FI Integrators API
  slug: lifi-integrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-integrators-api-openapi.yml
- filename: lifi-quote-api-openapi.yml
  format: yaml
  label: LI.FI Quote API
  slug: lifi-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-quote-api-openapi.yml
- filename: lifi-relayer-api-openapi.yml
  format: yaml
  label: LI.FI Relayer API
  slug: lifi-relayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-relayer-api-openapi.yml
- filename: lifi-status-api-openapi.yml
  format: yaml
  label: LI.FI Status API
  slug: lifi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-status-api-openapi.yml
- filename: lifi-token-api-openapi.yml
  format: yaml
  label: LI.FI Token API
  slug: lifi-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-token-api-openapi.yml
- filename: lifi-tokens-api-openapi.yml
  format: yaml
  label: LI.FI Tokens API
  slug: lifi-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-tokens-api-openapi.yml
- filename: lifi-tools-api-openapi.yml
  format: yaml
  label: LI.FI Tools API
  slug: lifi-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-tools-api-openapi.yml
- filename: lifi-call-data-api-openapi.yml
  format: yaml
  label: LI.FI Call Data API
  slug: lifi-call-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifi/openapi/lifi-call-data-api-openapi.yml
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
  domain: li.fi
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:13:29 2027 GMT
  host: li.fi
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 02:34:32 2027 GMT
  host: docs.li.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:50:29 2027 GMT
  host: order.li.fi
  hsts: null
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
name: LI.FI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LI.FI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LI.FI
provider_slug: lifi
slug: lifi-domain-security
source_filename: lifi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: li.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:13:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.li.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:34:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: order.li.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:50:29 2027 GMT\n  hsts: null\ndomains:\n- domain: li.fi\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifi/security/lifi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web3
- Blockchain
- Cross-Chain
- Bridge
- DEX Aggregation
- DeFi
- Payments
- Liquidity
- Yield
- Intents
- Agents
- Cryptocurrency
---
