---
api_specs:
- filename: navan-bookings-api-openapi.yml
  format: yaml
  label: Navan Bookings API
  slug: navan-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-bookings-api-openapi.yml
- filename: navan-custom-fields-api-openapi.yml
  format: yaml
  label: Navan Custom Fields API
  slug: navan-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-custom-fields-api-openapi.yml
- filename: navan-fees-and-adjustments-api-openapi.yml
  format: yaml
  label: Navan Fees and Adjustments API
  slug: navan-fees-and-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-fees-and-adjustments-api-openapi.yml
- filename: navan-receipts-api-openapi.yml
  format: yaml
  label: Navan Receipts API
  slug: navan-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-receipts-api-openapi.yml
- filename: navan-transactions-api-openapi.yml
  format: yaml
  label: Navan Transactions API
  slug: navan-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-transactions-api-openapi.yml
- filename: navan-users-api-openapi.yml
  format: yaml
  label: Navan Users API
  slug: navan-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-users-api-openapi.yml
- filename: navan-webhooks-api-openapi.yml
  format: yaml
  label: Navan Webhooks API
  slug: navan-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navan/openapi/navan-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: navan.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 16:54:21 2027 GMT
  host: navan.com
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
- cert_expires: Feb 13 16:54:21 2027 GMT
  host: developer.navan.com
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
- cert_expires: Feb 13 16:54:21 2027 GMT
  host: api.navan.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Navan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Navan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Navan
provider_slug: navan
slug: navan-domain-security
source_filename: navan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: navan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.navan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.navan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: navan.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild\
  \ \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navan/security/navan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Corporate Travel
- Expense Management
- Corporate Cards
- Spend Management
- T&E
- Fintech
- Business Travel
---
