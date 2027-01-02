---
api_specs:
- filename: slope-auth-api-openapi.yml
  format: yaml
  label: Slope Auth API
  slug: slope-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-auth-api-openapi.yml
- filename: slope-customers-api-openapi.yml
  format: yaml
  label: Slope Customers API
  slug: slope-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-customers-api-openapi.yml
- filename: slope-files-api-openapi.yml
  format: yaml
  label: Slope Files API
  slug: slope-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-files-api-openapi.yml
- filename: slope-orders-api-openapi.yml
  format: yaml
  label: Slope Orders API
  slug: slope-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-orders-api-openapi.yml
- filename: slope-payout-accounts-api-openapi.yml
  format: yaml
  label: Slope Payout Accounts API
  slug: slope-payout-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-payout-accounts-api-openapi.yml
- filename: slope-persons-api-openapi.yml
  format: yaml
  label: Slope Persons API
  slug: slope-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-persons-api-openapi.yml
- filename: slope-prescreens-api-openapi.yml
  format: yaml
  label: Slope Prescreens API
  slug: slope-prescreens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-prescreens-api-openapi.yml
- filename: slope-simulation-api-openapi.yml
  format: yaml
  label: Slope Simulation API
  slug: slope-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-simulation-api-openapi.yml
- filename: slope-transactions-api-openapi.yml
  format: yaml
  label: Slope Transactions API
  slug: slope-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-transactions-api-openapi.yml
- filename: slope-user-links-api-openapi.yml
  format: yaml
  label: Slope User Links API
  slug: slope-user-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slope/openapi/slope-user-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slopepay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 27 20:27:00 2027 GMT
  host: www.slopepay.com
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
- cert_expires: Jan 22 19:21:17 2027 GMT
  host: developers.slopepay.com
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
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: api.slopepay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Slope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slope, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Slope
provider_slug: slope
slug: slope-domain-security
source_filename: slope-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slopepay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 20:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.slopepay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:21:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.slopepay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: slopepay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slope/security/slope-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Embedded Finance
- Buy Now Pay Later
- Lending
- Credit
- B2B
- Checkout
---
