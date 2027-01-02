---
api_specs:
- filename: gauntlet-prices-api-openapi.yml
  format: yaml
  label: Gauntlet Prices API
  slug: gauntlet-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-prices-api-openapi.yml
- filename: gauntlet-system-api-openapi.yml
  format: yaml
  label: Gauntlet System API
  slug: gauntlet-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-system-api-openapi.yml
- filename: gauntlet-tvl-api-openapi.yml
  format: yaml
  label: Gauntlet TVL API
  slug: gauntlet-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-tvl-api-openapi.yml
- filename: gauntlet-users-api-openapi.yml
  format: yaml
  label: Gauntlet Users API
  slug: gauntlet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-users-api-openapi.yml
- filename: gauntlet-vaults-api-openapi.yml
  format: yaml
  label: Gauntlet Vaults API
  slug: gauntlet-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-vaults-api-openapi.yml
- filename: gauntlet-strategies-api-openapi.yml
  format: yaml
  label: Gauntlet Strategies API
  slug: gauntlet-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-strategies-api-openapi.yml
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
  domain: gauntlet.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - notion
  - openai
hosts:
- cert_expires: Feb 25 07:57:35 2027 GMT
  host: www.gauntlet.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 14:42:19 2027 GMT
  host: docs.gauntlet.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 14:47:21 2027 GMT
  host: api.gauntlet.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gauntlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gauntlet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Gauntlet
provider_slug: gauntlet
slug: gauntlet-domain-security
source_filename: gauntlet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gauntlet.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:57:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.gauntlet.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:42:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gauntlet.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:47:21 2027 GMT\n  hsts: false\ndomains:\n- domain: gauntlet.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gauntlet/security/gauntlet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Crypto Data
- DeFi
- Risk Management
- Yield
- Vault
- Blockchain
- Web3
- Financial Modeling
---
