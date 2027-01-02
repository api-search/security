---
api_specs:
- filename: fifth-third-bancorp-auth-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Auth API
  slug: fifth-third-bancorp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-auth-api-openapi.yml
- filename: fifth-third-bancorp-combined-transfers-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Combined Transfers API
  slug: fifth-third-bancorp-combined-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-combined-transfers-api-openapi.yml
- filename: fifth-third-bancorp-custodial-accounts-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Custodial Accounts API
  slug: fifth-third-bancorp-custodial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-custodial-accounts-api-openapi.yml
- filename: fifth-third-bancorp-customer-products-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Customer Products API
  slug: fifth-third-bancorp-customer-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-customer-products-api-openapi.yml
- filename: fifth-third-bancorp-customers-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Customers API
  slug: fifth-third-bancorp-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-customers-api-openapi.yml
- filename: fifth-third-bancorp-pools-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Pools API
  slug: fifth-third-bancorp-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-pools-api-openapi.yml
- filename: fifth-third-bancorp-products-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Products API
  slug: fifth-third-bancorp-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-products-api-openapi.yml
- filename: fifth-third-bancorp-returns-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Returns API
  slug: fifth-third-bancorp-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-returns-api-openapi.yml
- filename: fifth-third-bancorp-sandbox-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Sandbox API
  slug: fifth-third-bancorp-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-sandbox-api-openapi.yml
- filename: fifth-third-bancorp-synthetic-accounts-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Synthetic Accounts API
  slug: fifth-third-bancorp-synthetic-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-synthetic-accounts-api-openapi.yml
- filename: fifth-third-bancorp-transactions-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Transactions API
  slug: fifth-third-bancorp-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-transactions-api-openapi.yml
- filename: fifth-third-bancorp-transfers-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Transfers API
  slug: fifth-third-bancorp-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-transfers-api-openapi.yml
- filename: fifth-third-bancorp-virtual-reference-numbers-api-openapi.yml
  format: yaml
  label: Fifth Third Bancorp Virtual Reference Numbers API
  slug: fifth-third-bancorp-virtual-reference-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fifth-third-bancorp/openapi/fifth-third-bancorp-virtual-reference-numbers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 53.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: newline53.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.53.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:18:39 2027 GMT
  host: developers.newline53.com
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
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: sandbox.newline53.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fifth Third Bancorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fifth Third Bancorp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fifth Third Bancorp
provider_slug: fifth-third-bancorp
slug: fifth-third-bancorp-domain-security
source_filename: fifth-third-bancorp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.53.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\n- host: developers.newline53.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:18:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.newline53.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 53.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: newline53.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fifth-third-bancorp/security/fifth-third-bancorp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- United States
- Embedded Finance
- Banking as a Service
- Payments
- ACH
- Real-Time Payments
- Deposits
- Card Issuing
- Commercial Banking
- Consumer Lending
- Wealth Management
- Treasury Management
- Super-Regional Bank
- Fortune 500
---
