---
api_specs:
- filename: lorum-accounts-api-openapi.yml
  format: yaml
  label: Lorum Accounts API
  slug: lorum-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-accounts-api-openapi.yml
- filename: lorum-customers-api-openapi.yml
  format: yaml
  label: Lorum Customers API
  slug: lorum-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-customers-api-openapi.yml
- filename: lorum-customers-v2-api-openapi.yml
  format: yaml
  label: Lorum Customers V2 API
  slug: lorum-customers-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-customers-v2-api-openapi.yml
- filename: lorum-documents-api-openapi.yml
  format: yaml
  label: Lorum Documents API
  slug: lorum-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-documents-api-openapi.yml
- filename: lorum-exchange-api-openapi.yml
  format: yaml
  label: Lorum Exchange API
  slug: lorum-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-exchange-api-openapi.yml
- filename: lorum-internal-transfers-api-openapi.yml
  format: yaml
  label: Lorum Internal Transfers API
  slug: lorum-internal-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-internal-transfers-api-openapi.yml
- filename: lorum-payments-api-openapi.yml
  format: yaml
  label: Lorum Payments API
  slug: lorum-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-payments-api-openapi.yml
- filename: lorum-simulation-api-openapi.yml
  format: yaml
  label: Lorum Simulation API
  slug: lorum-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-simulation-api-openapi.yml
- filename: lorum-transactions-api-openapi.yml
  format: yaml
  label: Lorum Transactions API
  slug: lorum-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-transactions-api-openapi.yml
- filename: lorum-oauth-api-openapi.yml
  format: yaml
  label: Lorum OAUTH API
  slug: lorum-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorum/openapi/lorum-oauth-api-openapi.yml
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
  domain: lorum.com
  mta_sts: false
  mx: 4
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
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fuse.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 20 21:49:52 2027 GMT
  host: www.lorum.com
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
- cert_expires: Feb 23 00:17:49 2027 GMT
  host: docs.lorum.com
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
- cert_expires: Feb 22 19:15:27 2027 GMT
  host: api.fuse.me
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
name: Lorum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lorum, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lorum
provider_slug: lorum
slug: lorum-domain-security
source_filename: lorum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lorum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:49:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lorum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:17:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fuse.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:15:27 2027 GMT\n  hsts: null\ndomains:\n- domain: lorum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fuse.me\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lorum/security/lorum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Payments
- Banking
- Clearing
- Settlement
- Treasury
- Multi-Currency
- Account
- Foreign Exchange
- Webhook
---
