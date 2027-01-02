---
api_specs:
- filename: brite-payments-assets-api-openapi.yml
  format: yaml
  label: Brite Payments Assets API
  slug: brite-payments-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-assets-api-openapi.yml
- filename: brite-payments-bank-account-api-openapi.yml
  format: yaml
  label: Brite Payments Bank Account API
  slug: brite-payments-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-bank-account-api-openapi.yml
- filename: brite-payments-brite-payments-api-api-openapi.yml
  format: yaml
  label: Brite Payments Brite Payments API
  slug: brite-payments-brite-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-brite-payments-api-api-openapi.yml
- filename: brite-payments-callback-api-openapi.yml
  format: yaml
  label: Brite Payments Callback API
  slug: brite-payments-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-callback-api-openapi.yml
- filename: brite-payments-session-api-openapi.yml
  format: yaml
  label: Brite Payments Session API
  slug: brite-payments-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-session-api-openapi.yml
- filename: brite-payments-transaction-api-openapi.yml
  format: yaml
  label: Brite Payments Transaction API
  slug: brite-payments-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brite-payments/openapi/brite-payments-transaction-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: britepayments.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - slack
- bimi: false
  caa:
  - 0 issue "buypass.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "buypass.no"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: britepaymentgroup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 18:35:26 2027 GMT
  host: britepayments.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 08:44:55 2027 GMT
  host: docs.britepayments.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:19:45 2027 GMT
  host: sandbox.britepaymentgroup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brite Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brite Payments, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brite Payments
provider_slug: brite-payments
slug: brite-payments-domain-security
source_filename: brite-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: britepayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:35:26 2027 GMT\n  hsts: false\n- host: docs.britepayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 08:44:55 2027 GMT\n  hsts: false\n- host: sandbox.britepaymentgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: britepayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: britepaymentgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"buypass.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"buypass.no\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brite-payments/security/brite-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Europe
- Online Payments
---
