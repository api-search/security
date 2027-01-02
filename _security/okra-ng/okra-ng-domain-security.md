---
api_specs:
- filename: okra-ng-accounts-api-openapi.yml
  format: yaml
  label: Okra Accounts API
  slug: okra-ng-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-accounts-api-openapi.yml
- filename: okra-ng-auth-api-openapi.yml
  format: yaml
  label: Okra Auth API
  slug: okra-ng-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-auth-api-openapi.yml
- filename: okra-ng-balance-api-openapi.yml
  format: yaml
  label: Okra Balance API
  slug: okra-ng-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-balance-api-openapi.yml
- filename: okra-ng-identity-api-openapi.yml
  format: yaml
  label: Okra Identity API
  slug: okra-ng-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-identity-api-openapi.yml
- filename: okra-ng-income-api-openapi.yml
  format: yaml
  label: Okra Income API
  slug: okra-ng-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-income-api-openapi.yml
- filename: okra-ng-payments-api-openapi.yml
  format: yaml
  label: Okra Payments API
  slug: okra-ng-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-payments-api-openapi.yml
- filename: okra-ng-transactions-api-openapi.yml
  format: yaml
  label: Okra Transactions API
  slug: okra-ng-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-transactions-api-openapi.yml
- filename: okra-ng-webhooks-api-openapi.yml
  format: yaml
  label: Okra Webhooks API
  slug: okra-ng-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-webhooks-api-openapi.yml
- filename: okra-ng-banks-api-openapi.yml
  format: yaml
  label: Okra Banks API
  slug: okra-ng-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-banks-api-openapi.yml
- filename: okra-ng-customers-api-openapi.yml
  format: yaml
  label: Okra Customers API
  slug: okra-ng-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-customers-api-openapi.yml
- filename: okra-ng-reports-api-openapi.yml
  format: yaml
  label: Okra Reports API
  slug: okra-ng-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-reports-api-openapi.yml
- filename: okra-ng-verification-api-openapi.yml
  format: yaml
  label: Okra Verification API
  slug: okra-ng-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-verification-api-openapi.yml
- filename: okra-ng-wallet-api-openapi.yml
  format: yaml
  label: Okra Wallet API
  slug: okra-ng-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okra-ng/openapi/okra-ng-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: okra.ng
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 09:01:03 2027 GMT
  host: okra.ng
  hsts: true
  hsts_max_age: 31536000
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
- host: docs.okra.ng
  https: false
  https_record:
    present: false
- host: api.okra.ng
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Okra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Okra, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Okra
provider_slug: okra-ng
slug: okra-ng-domain-security
source_filename: okra-ng-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: okra.ng\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:01:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.okra.ng\n  https_record:\n    present: false\n  https: false\n- host: api.okra.ng\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: okra.ng\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/okra-ng/security/okra-ng-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Open Banking
- Open Finance
- Fintech
- Africa
- Nigeria
- Financial Data
- Defunct
---
