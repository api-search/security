---
api_specs:
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Accounts API
  slug: swan-io-accounts-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Account Memberships API
  slug: swan-io-account-memberships-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Cards API
  slug: swan-io-cards-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Payments API
  slug: swan-io-payments-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Transactions API
  slug: swan-io-transactions-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Onboarding API
  slug: swan-io-onboarding-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
- filename: swan-io.postman_collection.json
  format: json
  label: Swan Users and Consents API
  slug: swan-io-users-consents-api
  spec_type: Postman
  url: https://artifacts.apis.io/swan-io/collections/swan-io.postman_collection.json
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
  domain: swan.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb  9 06:25:58 2027 GMT
  host: www.swan.io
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
- cert_expires: Mar 15 23:05:44 2027 GMT
  host: docs.swan.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.swan.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swan
provider_slug: swan-io
slug: swan-io-domain-security
source_filename: swan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.swan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:05:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.swan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: swan.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swan-io/security/swan-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Embedded Banking
- Banking as a Service
- Payments
- Account
- Cards
- IBAN
- SEPA
- Europe
- France
- Fintech
- GraphQL
- Embedded Finance
---
