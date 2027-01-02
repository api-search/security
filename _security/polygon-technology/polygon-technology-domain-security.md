---
api_specs:
- filename: polygon-technology-auth-api-openapi.yml
  format: yaml
  label: Polygon Labs Auth API
  slug: polygon-technology-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-auth-api-openapi.yml
- filename: polygon-technology-cash-ins-api-openapi.yml
  format: yaml
  label: Polygon Labs Cash Ins API
  slug: polygon-technology-cash-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-cash-ins-api-openapi.yml
- filename: polygon-technology-counterparties-api-openapi.yml
  format: yaml
  label: Polygon Labs Counterparties API
  slug: polygon-technology-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-counterparties-api-openapi.yml
- filename: polygon-technology-customers-api-openapi.yml
  format: yaml
  label: Polygon Labs Customers API
  slug: polygon-technology-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-customers-api-openapi.yml
- filename: polygon-technology-deposit-addresses-api-openapi.yml
  format: yaml
  label: Polygon Labs Deposit Addresses API
  slug: polygon-technology-deposit-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-deposit-addresses-api-openapi.yml
- filename: polygon-technology-external-accounts-api-openapi.yml
  format: yaml
  label: Polygon Labs External Accounts API
  slug: polygon-technology-external-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-external-accounts-api-openapi.yml
- filename: polygon-technology-net-info-api-openapi.yml
  format: yaml
  label: Polygon Labs Net Info API
  slug: polygon-technology-net-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-net-info-api-openapi.yml
- filename: polygon-technology-networks-api-openapi.yml
  format: yaml
  label: Polygon Labs Networks API
  slug: polygon-technology-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-networks-api-openapi.yml
- filename: polygon-technology-polygon-labs-api-api-openapi.yml
  format: yaml
  label: Polygon Labs Polygon Labs API
  slug: polygon-technology-polygon-labs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-polygon-labs-api-api-openapi.yml
- filename: polygon-technology-quotes-api-openapi.yml
  format: yaml
  label: Polygon Labs Quotes API
  slug: polygon-technology-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-quotes-api-openapi.yml
- filename: polygon-technology-status-api-openapi.yml
  format: yaml
  label: Polygon Labs Status API
  slug: polygon-technology-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-status-api-openapi.yml
- filename: polygon-technology-transactions-api-openapi.yml
  format: yaml
  label: Polygon Labs Transactions API
  slug: polygon-technology-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-transactions-api-openapi.yml
- filename: polygon-technology-virtual-accounts-api-openapi.yml
  format: yaml
  label: Polygon Labs Virtual Accounts API
  slug: polygon-technology-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-virtual-accounts-api-openapi.yml
- filename: polygon-technology-wallets-api-openapi.yml
  format: yaml
  label: Polygon Labs Wallets API
  slug: polygon-technology-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-wallets-api-openapi.yml
- filename: polygon-technology-webhooks-api-openapi.yml
  format: yaml
  label: Polygon Labs Webhooks API
  slug: polygon-technology-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygon-technology/openapi/polygon-technology-webhooks-api-openapi.yml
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
  domain: polygon.technology
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - notion
  - openai
hosts:
- cert_expires: Feb 15 13:35:08 2027 GMT
  host: polygon.technology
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
- cert_expires: Feb 23 14:17:44 2027 GMT
  host: docs.polygon.technology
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
- cert_expires: Feb 26 19:19:01 2027 GMT
  host: sandbox-api.polygon.technology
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
name: Polygon Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polygon Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Polygon Labs
provider_slug: polygon-technology
slug: polygon-technology-domain-security
source_filename: polygon-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polygon.technology\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:35:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.polygon.technology\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:17:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox-api.polygon.technology\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:19:01 2027 GMT\n  hsts: null\ndomains:\n- domain: polygon.technology\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polygon-technology/security/polygon-technology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Payments
- Blockchain
- Stablecoins
- Developer Platform
---
