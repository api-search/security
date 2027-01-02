---
api_specs:
- filename: temenos-transact-accounts-api-openapi.yml
  format: yaml
  label: Temenos Transact Accounts API
  slug: temenos-transact-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-accounts-api-openapi.yml
- filename: temenos-transact-beneficiaries-api-openapi.yml
  format: yaml
  label: Temenos Transact Beneficiaries API
  slug: temenos-transact-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-beneficiaries-api-openapi.yml
- filename: temenos-transact-cards-api-openapi.yml
  format: yaml
  label: Temenos Transact Cards API
  slug: temenos-transact-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-cards-api-openapi.yml
- filename: temenos-transact-customers-api-openapi.yml
  format: yaml
  label: Temenos Transact Customers API
  slug: temenos-transact-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-customers-api-openapi.yml
- filename: temenos-transact-deposits-api-openapi.yml
  format: yaml
  label: Temenos Transact Deposits API
  slug: temenos-transact-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-deposits-api-openapi.yml
- filename: temenos-transact-loans-api-openapi.yml
  format: yaml
  label: Temenos Transact Loans API
  slug: temenos-transact-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-loans-api-openapi.yml
- filename: temenos-transact-payments-api-openapi.yml
  format: yaml
  label: Temenos Transact Payments API
  slug: temenos-transact-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-payments-api-openapi.yml
- filename: temenos-transact-products-api-openapi.yml
  format: yaml
  label: Temenos Transact Products API
  slug: temenos-transact-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-products-api-openapi.yml
- filename: temenos-transact-reference-data-api-openapi.yml
  format: yaml
  label: Temenos Transact Reference Data API
  slug: temenos-transact-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-reference-data-api-openapi.yml
- filename: temenos-transact-transactions-api-openapi.yml
  format: yaml
  label: Temenos Transact Transactions API
  slug: temenos-transact-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temenos-transact/openapi/temenos-transact-transactions-api-openapi.yml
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
  domain: temenos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 26 22:12:09 2027 GMT
  host: developer.temenos.com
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
  tls_version: TLSv1.2
- cert_expires: Jan 26 22:12:09 2027 GMT
  host: www.temenos.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: api.temenos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Temenos Transact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Temenos Transact, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Temenos Transact
provider_slug: temenos-transact
slug: temenos-transact-domain-security
source_filename: temenos-transact-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.temenos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 22:12:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.temenos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 22:12:09 2027 GMT\n  hsts: false\n- host: api.temenos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: temenos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/temenos-transact/security/temenos-transact-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Banking
- Core Banking
- Digital Banking
- Enterprise
- Financial Services
- Fintech
---
