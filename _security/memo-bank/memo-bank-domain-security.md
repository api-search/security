---
api_specs:
- filename: memo-bank-account-assessments-api-openapi.yml
  format: yaml
  label: Memo Bank Account assessments API
  slug: memo-bank-account-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-account-assessments-api-openapi.yml
- filename: memo-bank-accounts-api-openapi.yml
  format: yaml
  label: Memo Bank Accounts API
  slug: memo-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-accounts-api-openapi.yml
- filename: memo-bank-ais-api-openapi.yml
  format: yaml
  label: Memo Bank AIS API
  slug: memo-bank-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-ais-api-openapi.yml
- filename: memo-bank-attachments-api-openapi.yml
  format: yaml
  label: Memo Bank Attachments API
  slug: memo-bank-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-attachments-api-openapi.yml
- filename: memo-bank-collections-api-openapi.yml
  format: yaml
  label: Memo Bank Collections API
  slug: memo-bank-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-collections-api-openapi.yml
- filename: memo-bank-mandate-signature-requests-api-openapi.yml
  format: yaml
  label: Memo Bank Mandate signature requests API
  slug: memo-bank-mandate-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-mandate-signature-requests-api-openapi.yml
- filename: memo-bank-pis-api-openapi.yml
  format: yaml
  label: Memo Bank PIS API
  slug: memo-bank-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-pis-api-openapi.yml
- filename: memo-bank-sandbox-api-openapi.yml
  format: yaml
  label: Memo Bank Sandbox API
  slug: memo-bank-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-sandbox-api-openapi.yml
- filename: memo-bank-transactions-api-openapi.yml
  format: yaml
  label: Memo Bank Transactions API
  slug: memo-bank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-transactions-api-openapi.yml
- filename: memo-bank-transfers-api-openapi.yml
  format: yaml
  label: Memo Bank Transfers API
  slug: memo-bank-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-transfers-api-openapi.yml
- filename: memo-bank-webhook-api-openapi.yml
  format: yaml
  label: Memo Bank Webhook API
  slug: memo-bank-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-webhook-api-openapi.yml
- filename: memo-bank-webhooks-api-openapi.yml
  format: yaml
  label: Memo Bank Webhooks API
  slug: memo-bank-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-webhooks-api-openapi.yml
- filename: memo-bank-wire-transfers-api-openapi.yml
  format: yaml
  label: Memo Bank Wire Transfers API
  slug: memo-bank-wire-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-wire-transfers-api-openapi.yml
- filename: memo-bank-ibans-api-openapi.yml
  format: yaml
  label: Memo Bank IBA Ns API
  slug: memo-bank-ibans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-ibans-api-openapi.yml
- filename: memo-bank-oauth2-api-openapi.yml
  format: yaml
  label: Memo Bank O Auth2 API
  slug: memo-bank-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memo-bank/openapi/memo-bank-oauth2-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: memo.bank
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: memo.bank
  hsts: false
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
- cert_expires: Feb 13 18:14:17 2027 GMT
  host: docs.api.memo.bank
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 14:48:10 2027 GMT
  host: api.memo.bank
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
name: Memo Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Memo Bank, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Memo Bank
provider_slug: memo-bank
slug: memo-bank-domain-security
source_filename: memo-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memo.bank\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\n- host: docs.api.memo.bank\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:14:17 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.memo.bank\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:48:10 2027 GMT\n  hsts: null\ndomains:\n- domain: memo.bank\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memo-bank/security/memo-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech Insurtech
- Banking
- Business Banking
- Payments
- SEPA
- SEPA Direct Debit
- Virtual Iban
- Wire Transfers
- Open Banking
- PSD2
- Berlin Group
- Webhook
- MCP
- France
---
