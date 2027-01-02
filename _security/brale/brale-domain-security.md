---
api_specs:
- filename: brale-accounts-api-openapi.yml
  format: yaml
  label: Brale Accounts API
  slug: brale-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-accounts-api-openapi.yml
- filename: brale-addresses-api-openapi.yml
  format: yaml
  label: Brale Addresses API
  slug: brale-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-addresses-api-openapi.yml
- filename: brale-automations-api-openapi.yml
  format: yaml
  label: Brale Automations API
  slug: brale-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-automations-api-openapi.yml
- filename: brale-financial-institutions-api-openapi.yml
  format: yaml
  label: Brale Financial Institutions API
  slug: brale-financial-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-financial-institutions-api-openapi.yml
- filename: brale-orders-api-openapi.yml
  format: yaml
  label: Brale Orders API
  slug: brale-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-orders-api-openapi.yml
- filename: brale-plaid-api-openapi.yml
  format: yaml
  label: Brale Plaid API
  slug: brale-plaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-plaid-api-openapi.yml
- filename: brale-transfers-api-openapi.yml
  format: yaml
  label: Brale Transfers API
  slug: brale-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brale/openapi/brale-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: brale.xyz
    published: true
  dnssec: true
  dnssec_validated: true
  domain: brale.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 14 11:38:36 2027 GMT
  host: www.brale.xyz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 12:23:10 2027 GMT
  host: docs.brale.xyz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 08:12:12 2027 GMT
  host: api.brale.xyz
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
name: Brale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brale, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Brale
provider_slug: brale
slug: brale-domain-security
source_filename: brale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brale.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.brale.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:23:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.brale.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:12:12 2027 GMT\n  hsts: null\ndomains:\n- domain: brale.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  -\
  \ apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: brale.xyz\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/brale/security/brale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Stablecoins
- Stablecoin Issuance
- Payments
- Blockchain
- Cryptocurrency
- Fintech
- Financial Services
- Custody
- Tokenization
- On-Ramp
- Off-Ramp
- A2A
---
