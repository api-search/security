---
api_specs:
- filename: cfx-labs-cash-api-openapi.yml
  format: yaml
  label: CFX Labs Cash API
  slug: cfx-labs-cash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-cash-api-openapi.yml
- filename: cfx-labs-deposit-api-openapi.yml
  format: yaml
  label: CFX Labs Deposit API
  slug: cfx-labs-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-deposit-api-openapi.yml
- filename: cfx-labs-deposit-memos-api-openapi.yml
  format: yaml
  label: CFX Labs Deposit Memos API
  slug: cfx-labs-deposit-memos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-deposit-memos-api-openapi.yml
- filename: cfx-labs-escrow-transfers-api-openapi.yml
  format: yaml
  label: CFX Labs Escrow Transfers API
  slug: cfx-labs-escrow-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-escrow-transfers-api-openapi.yml
- filename: cfx-labs-identity-api-openapi.yml
  format: yaml
  label: CFX Labs Identity API
  slug: cfx-labs-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-identity-api-openapi.yml
- filename: cfx-labs-identity-documents-api-openapi.yml
  format: yaml
  label: CFX Labs Identity Documents API
  slug: cfx-labs-identity-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-identity-documents-api-openapi.yml
- filename: cfx-labs-ledger-accounts-api-openapi.yml
  format: yaml
  label: CFX Labs Ledger Accounts API
  slug: cfx-labs-ledger-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-ledger-accounts-api-openapi.yml
- filename: cfx-labs-payment-instruments-api-openapi.yml
  format: yaml
  label: CFX Labs Payment Instruments API
  slug: cfx-labs-payment-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-payment-instruments-api-openapi.yml
- filename: cfx-labs-products-api-openapi.yml
  format: yaml
  label: CFX Labs Products API
  slug: cfx-labs-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-products-api-openapi.yml
- filename: cfx-labs-transfer-requests-api-openapi.yml
  format: yaml
  label: CFX Labs Transfer Requests API
  slug: cfx-labs-transfer-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-transfer-requests-api-openapi.yml
- filename: cfx-labs-us-bank-ach-api-openapi.yml
  format: yaml
  label: CFX Labs US Bank ACH API
  slug: cfx-labs-us-bank-ach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cfx-labs/openapi/cfx-labs-us-bank-ach-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cfx.to
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: cfx.to
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 20:58:32 2027 GMT
  host: docs.cfx.to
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
- cert_expires: Jun 16 02:12:28 2027 GMT
  host: api.cfx.to
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CFX Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CFX Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CFX Labs
provider_slug: cfx-labs
slug: cfx-labs-domain-security
source_filename: cfx-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cfx.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: false\n- host: docs.cfx.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:58:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cfx.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 02:12:28 2027 GMT\n  hsts: null\ndomains:\n- domain: cfx.to\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0\
  \ issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cfx-labs/security/cfx-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Banking
- Payments
- Programmable
- Company
---
