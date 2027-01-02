---
api_specs:
- filename: teahouse-logs-api-openapi.yml
  format: yaml
  label: Teahouse Finance Logs API
  slug: teahouse-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teahouse/openapi/teahouse-logs-api-openapi.yml
- filename: teahouse-performance-api-openapi.yml
  format: yaml
  label: Teahouse Finance Performance API
  slug: teahouse-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teahouse/openapi/teahouse-performance-api-openapi.yml
- filename: teahouse-vaults-api-openapi.yml
  format: yaml
  label: Teahouse Finance Vaults API
  slug: teahouse-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teahouse/openapi/teahouse-vaults-api-openapi.yml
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
  dnssec_validated: false
  domain: teahouse.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 20 08:58:45 2027 GMT
  host: teahouse.finance
  hsts: false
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
- cert_expires: Feb 20 08:58:45 2027 GMT
  host: docs.teahouse.finance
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
- cert_expires: Feb 20 08:58:45 2027 GMT
  host: vault-content-api.teahouse.finance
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teahouse Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teahouse Finance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Teahouse Finance
provider_slug: teahouse
slug: teahouse-domain-security
source_filename: teahouse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teahouse.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:58:45 2027 GMT\n  hsts: false\n- host: docs.teahouse.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:58:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: vault-content-api.teahouse.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:58:45 2027 GMT\n  hsts: null\ndomains:\n- domain: teahouse.finance\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teahouse/security/teahouse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Blockchain
- Vault
- Liquidity Management
- Asset Management
- Uniswap
- Web3
---
