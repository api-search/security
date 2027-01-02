---
api_specs:
- filename: metalend-ai-agent-guide-api-openapi.yml
  format: yaml
  label: MetaLend AI Agent Guide API
  slug: metalend-ai-agent-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-ai-agent-guide-api-openapi.yml
- filename: metalend-auth-api-openapi.yml
  format: yaml
  label: MetaLend Auth API
  slug: metalend-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-auth-api-openapi.yml
- filename: metalend-balances-api-openapi.yml
  format: yaml
  label: MetaLend Balances API
  slug: metalend-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-balances-api-openapi.yml
- filename: metalend-deposits-api-openapi.yml
  format: yaml
  label: MetaLend Deposits API
  slug: metalend-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-deposits-api-openapi.yml
- filename: metalend-pools-api-openapi.yml
  format: yaml
  label: MetaLend Pools API
  slug: metalend-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-pools-api-openapi.yml
- filename: metalend-rewards-api-openapi.yml
  format: yaml
  label: MetaLend Rewards API
  slug: metalend-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-rewards-api-openapi.yml
- filename: metalend-services-api-openapi.yml
  format: yaml
  label: MetaLend Services API
  slug: metalend-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-services-api-openapi.yml
- filename: metalend-transaction-costs-api-openapi.yml
  format: yaml
  label: MetaLend Transaction Costs API
  slug: metalend-transaction-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-transaction-costs-api-openapi.yml
- filename: metalend-user-configuration-api-openapi.yml
  format: yaml
  label: MetaLend User Configuration API
  slug: metalend-user-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-user-configuration-api-openapi.yml
- filename: metalend-withdrawals-api-openapi.yml
  format: yaml
  label: MetaLend Withdrawals API
  slug: metalend-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metalend/openapi/metalend-withdrawals-api-openapi.yml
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
  dnssec_validated: false
  domain: metalend.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 17:15:07 2027 GMT
  host: metalend.tech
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
- cert_expires: Feb 28 17:15:07 2027 GMT
  host: developer.metalend.tech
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
- cert_expires: Feb 28 17:15:07 2027 GMT
  host: api.metalend.tech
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
name: MetaLend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MetaLend, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MetaLend
provider_slug: metalend
slug: metalend-domain-security
source_filename: metalend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metalend.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:15:07 2027 GMT\n  hsts: false\n- host: developer.metalend.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:15:07 2027 GMT\n  hsts: null\n- host: api.metalend.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:15:07 2027 GMT\n  hsts: null\ndomains:\n- domain: metalend.tech\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metalend/security/metalend-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Lending
- Yield
- Rebalancing
- Web3
- Stablecoins
- Payments
- Agent-Native
- Blockchain
---
