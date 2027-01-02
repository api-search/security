---
api_specs:
- filename: lemonmarkets-accounts-general-api-openapi.yml
  format: yaml
  label: 'lemon.markets Accounts: General API'
  slug: lemonmarkets-accounts-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-accounts-general-api-openapi.yml
- filename: lemonmarkets-accounts-id-v-api-openapi.yml
  format: yaml
  label: 'lemon.markets Accounts: ID+V API'
  slug: lemonmarkets-accounts-id-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-accounts-id-v-api-openapi.yml
- filename: lemonmarkets-batch-orders-api-openapi.yml
  format: yaml
  label: lemon.markets Batch Orders API
  slug: lemonmarkets-batch-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-batch-orders-api-openapi.yml
- filename: lemonmarkets-businesses-api-openapi.yml
  format: yaml
  label: lemon.markets Businesses API
  slug: lemonmarkets-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-businesses-api-openapi.yml
- filename: lemonmarkets-cash-settlement-api-openapi.yml
  format: yaml
  label: lemon.markets Cash Settlement API
  slug: lemonmarkets-cash-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-cash-settlement-api-openapi.yml
- filename: lemonmarkets-corporate-actions-api-openapi.yml
  format: yaml
  label: lemon.markets Corporate Actions API
  slug: lemonmarkets-corporate-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-corporate-actions-api-openapi.yml
- filename: lemonmarkets-documents-api-openapi.yml
  format: yaml
  label: lemon.markets Documents API
  slug: lemonmarkets-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-documents-api-openapi.yml
- filename: lemonmarkets-events-webhooks-api-openapi.yml
  format: yaml
  label: lemon.markets Events + Webhooks API
  slug: lemonmarkets-events-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-events-webhooks-api-openapi.yml
- filename: lemonmarkets-instruments-api-openapi.yml
  format: yaml
  label: lemon.markets Instruments API
  slug: lemonmarkets-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-instruments-api-openapi.yml
- filename: lemonmarkets-money-positions-api-openapi.yml
  format: yaml
  label: lemon.markets Money + Positions API
  slug: lemonmarkets-money-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-money-positions-api-openapi.yml
- filename: lemonmarkets-orders-api-openapi.yml
  format: yaml
  label: lemon.markets Orders API
  slug: lemonmarkets-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-orders-api-openapi.yml
- filename: lemonmarkets-persons-api-openapi.yml
  format: yaml
  label: lemon.markets Persons API
  slug: lemonmarkets-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-persons-api-openapi.yml
- filename: lemonmarkets-securities-accounts-api-openapi.yml
  format: yaml
  label: lemon.markets Securities Accounts API
  slug: lemonmarkets-securities-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-securities-accounts-api-openapi.yml
- filename: lemonmarkets-taxes-api-openapi.yml
  format: yaml
  label: lemon.markets Taxes API
  slug: lemonmarkets-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-taxes-api-openapi.yml
- filename: lemonmarkets-trades-api-openapi.yml
  format: yaml
  label: lemon.markets Trades API
  slug: lemonmarkets-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-trades-api-openapi.yml
- filename: lemonmarkets-treasury-mandates-api-openapi.yml
  format: yaml
  label: lemon.markets Treasury Mandates API
  slug: lemonmarkets-treasury-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-treasury-mandates-api-openapi.yml
- filename: lemonmarkets-workflows-api-openapi.yml
  format: yaml
  label: lemon.markets Workflows API
  slug: lemonmarkets-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonmarkets/openapi/lemonmarkets-workflows-api-openapi.yml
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
  domain: lemon.markets
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 20 14:19:37 2027 GMT
  host: www.lemon.markets
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:00:13 2027 GMT
  host: developer.lemon.markets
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.lemon.markets
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: lemon.markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lemon.markets, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: lemon.markets
provider_slug: lemonmarkets
slug: lemonmarkets-domain-security
source_filename: lemonmarkets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lemon.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:19:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.lemon.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:00:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lemon.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lemon.markets\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemonmarkets/security/lemonmarkets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Brokerage
- Investing
- Trading
- Embedded Finance
- Banking as a Service
- Securities
- Wealth Management
- Germany
- Europe
---
