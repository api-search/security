---
api_specs:
- filename: decentro-kyc-api-openapi.yml
  format: yaml
  label: Decentro KYC & Onboarding API
  slug: kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-kyc-api-openapi.yml
- filename: decentro-virtual-accounts-api-openapi.yml
  format: yaml
  label: Decentro Virtual Accounts API
  slug: virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-virtual-accounts-api-openapi.yml
- filename: decentro-accounts-api-openapi.yml
  format: yaml
  label: Decentro Accounts API
  slug: decentro-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-accounts-api-openapi.yml
- filename: decentro-forensics-api-openapi.yml
  format: yaml
  label: Decentro Forensics API
  slug: decentro-forensics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-forensics-api-openapi.yml
- filename: decentro-journals-api-openapi.yml
  format: yaml
  label: Decentro Journals API
  slug: decentro-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-journals-api-openapi.yml
- filename: decentro-transactions-api-openapi.yml
  format: yaml
  label: Decentro Transactions API
  slug: decentro-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-transactions-api-openapi.yml
- filename: decentro-verification-api-openapi.yml
  format: yaml
  label: Decentro Verification API
  slug: decentro-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-verification-api-openapi.yml
- filename: decentro-auth-api-openapi.yml
  format: yaml
  label: Decentro Auth API
  slug: decentro-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-auth-api-openapi.yml
- filename: decentro-banking-api-openapi.yml
  format: yaml
  label: Decentro Banking API
  slug: decentro-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-banking-api-openapi.yml
- filename: decentro-decentro-api-openapi.yml
  format: yaml
  label: Decentro Decentro API
  slug: decentro-decentro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-decentro-api-openapi.yml
- filename: decentro-deposit-simulation-api-openapi.yml
  format: yaml
  label: Decentro Deposit Simulation API
  slug: decentro-deposit-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-deposit-simulation-api-openapi.yml
- filename: decentro-payments-api-openapi.yml
  format: yaml
  label: Decentro Payments API
  slug: decentro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-payments-api-openapi.yml
- filename: decentro-collections-api-openapi.yml
  format: yaml
  label: Decentro Collections API
  slug: decentro-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decentro/openapi/decentro-collections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: decentro.tech
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - postman
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: decentro.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 09:24:54 2027 GMT
  host: docs.decentro.tech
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
- cert_expires: May 20 23:59:59 2027 GMT
  host: in.decentro.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Decentro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decentro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Decentro
provider_slug: decentro
slug: decentro-domain-security
source_filename: decentro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decentro.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\n- host: docs.decentro.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:24:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: in.decentro.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: decentro.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decentro/security/decentro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Banking as a Service
- Fintech
- India
- KYC
- Ledger
- Payments
- UPI
- Virtual Accounts
---
