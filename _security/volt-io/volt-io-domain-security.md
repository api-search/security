---
api_specs:
- filename: volt-io-account-holder-verification-api-openapi.yml
  format: yaml
  label: Volt Account Holder Verification API
  slug: volt-io-account-holder-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-account-holder-verification-api-openapi.yml
- filename: volt-io-accounts-api-openapi.yml
  format: yaml
  label: Volt Accounts API
  slug: volt-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-accounts-api-openapi.yml
- filename: volt-io-aliases-api-openapi.yml
  format: yaml
  label: Volt Aliases API
  slug: volt-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-aliases-api-openapi.yml
- filename: volt-io-named-accounts-api-openapi.yml
  format: yaml
  label: Volt Named Accounts API
  slug: volt-io-named-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-named-accounts-api-openapi.yml
- filename: volt-io-sandbox-api-openapi.yml
  format: yaml
  label: Volt Sandbox API
  slug: volt-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-sandbox-api-openapi.yml
- filename: volt-io-transactions-api-openapi.yml
  format: yaml
  label: Volt Transactions API
  slug: volt-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-transactions-api-openapi.yml
- filename: volt-io-trusted-accounts-api-openapi.yml
  format: yaml
  label: Volt Trusted accounts API
  slug: volt-io-trusted-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volt-io/openapi/volt-io-trusted-accounts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: volt.io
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
  - microsoft
  - slack
  - twilio
hosts:
- cert_expires: May 28 05:12:10 2027 GMT
  host: volt.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:13:57 2027 GMT
  host: docs.volt.io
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
- cert_expires: Jun 23 02:04:08 2027 GMT
  host: gateway.volt.io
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
name: Volt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Volt
provider_slug: volt-io
slug: volt-io-domain-security
source_filename: volt-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volt.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 05:12:10 2027 GMT\n  hsts: false\n- host: docs.volt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:13:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.volt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 02:04:08 2027 GMT\n  hsts: null\ndomains:\n- domain: volt.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volt-io/security/volt-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- United Kingdom
- Open Banking
- Account-to-Account
- Real-Time Payments
- Payment Initiation
- Payouts
- Recurring Payments
- Cross-Border
- Pay by Bank
---
