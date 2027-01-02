---
api_specs:
- filename: moneygram-accounts-api-openapi.yml
  format: yaml
  label: MoneyGram Accounts API
  slug: moneygram-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-accounts-api-openapi.yml
- filename: moneygram-amend-api-openapi.yml
  format: yaml
  label: MoneyGram Amend API
  slug: moneygram-amend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-amend-api-openapi.yml
- filename: moneygram-fx-rate-api-openapi.yml
  format: yaml
  label: MoneyGram Fx Rate API
  slug: moneygram-fx-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-fx-rate-api-openapi.yml
- filename: moneygram-oauth-api-openapi.yml
  format: yaml
  label: MoneyGram OAuth API
  slug: moneygram-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-oauth-api-openapi.yml
- filename: moneygram-partnerconnect-api-openapi.yml
  format: yaml
  label: MoneyGram Partnerconnect API
  slug: moneygram-partnerconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-partnerconnect-api-openapi.yml
- filename: moneygram-reference-data-api-openapi.yml
  format: yaml
  label: MoneyGram Reference Data API
  slug: moneygram-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-reference-data-api-openapi.yml
- filename: moneygram-transactions-api-openapi.yml
  format: yaml
  label: MoneyGram Transactions API
  slug: moneygram-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-transactions-api-openapi.yml
- filename: moneygram-transfer-api-openapi.yml
  format: yaml
  label: MoneyGram Transfer API
  slug: moneygram-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-transfer-api-openapi.yml
- filename: moneygram-transfers-api-openapi.yml
  format: yaml
  label: MoneyGram Transfers API
  slug: moneygram-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moneygram/openapi/moneygram-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moneygram.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Apr  9 01:21:16 2027 GMT
  host: www.moneygram.com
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
- cert_expires: Feb 15 19:07:15 2027 GMT
  host: developer.moneygram.com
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
- cert_expires: Jan  4 20:38:45 2027 GMT
  host: sandboxapi.moneygram.com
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
name: MoneyGram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoneyGram, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MoneyGram
provider_slug: moneygram
slug: moneygram-domain-security
source_filename: moneygram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moneygram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 01:21:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developer.moneygram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:07:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandboxapi.moneygram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 20:38:45 2027 GMT\n  hsts: null\ndomains:\n- domain: moneygram.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n\
  \  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moneygram/security/moneygram-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Money
- Payments
- Transfer
- Fintech
- Global
---
