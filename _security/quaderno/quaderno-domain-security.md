---
api_specs:
- filename: quaderno-authentication-api-openapi.yml
  format: yaml
  label: Quaderno Authentication API
  slug: quaderno-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-authentication-api-openapi.yml
- filename: quaderno-checkout-api-openapi.yml
  format: yaml
  label: Quaderno Checkout API
  slug: quaderno-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-checkout-api-openapi.yml
- filename: quaderno-contacts-api-openapi.yml
  format: yaml
  label: Quaderno Contacts API
  slug: quaderno-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-contacts-api-openapi.yml
- filename: quaderno-credits-api-openapi.yml
  format: yaml
  label: Quaderno Credits API
  slug: quaderno-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-credits-api-openapi.yml
- filename: quaderno-estimates-api-openapi.yml
  format: yaml
  label: Quaderno Estimates API
  slug: quaderno-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-estimates-api-openapi.yml
- filename: quaderno-evidences-api-openapi.yml
  format: yaml
  label: Quaderno Evidences API
  slug: quaderno-evidences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-evidences-api-openapi.yml
- filename: quaderno-expenses-api-openapi.yml
  format: yaml
  label: Quaderno Expenses API
  slug: quaderno-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-expenses-api-openapi.yml
- filename: quaderno-invoices-api-openapi.yml
  format: yaml
  label: Quaderno Invoices API
  slug: quaderno-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-invoices-api-openapi.yml
- filename: quaderno-items-api-openapi.yml
  format: yaml
  label: Quaderno Items API
  slug: quaderno-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-items-api-openapi.yml
- filename: quaderno-payments-api-openapi.yml
  format: yaml
  label: Quaderno Payments API
  slug: quaderno-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-payments-api-openapi.yml
- filename: quaderno-recurring-api-openapi.yml
  format: yaml
  label: Quaderno Recurring API
  slug: quaderno-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-recurring-api-openapi.yml
- filename: quaderno-taxes-api-openapi.yml
  format: yaml
  label: Quaderno Taxes API
  slug: quaderno-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-taxes-api-openapi.yml
- filename: quaderno-transactions-api-openapi.yml
  format: yaml
  label: Quaderno Transactions API
  slug: quaderno-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-transactions-api-openapi.yml
- filename: quaderno-webhooks-api-openapi.yml
  format: yaml
  label: Quaderno Webhooks API
  slug: quaderno-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quaderno/openapi/quaderno-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quaderno.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - stripe
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quadernoapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 20:36:45 2027 GMT
  host: quaderno.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:43:56 2027 GMT
  host: developers.quaderno.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: account_name.quadernoapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''account_nam'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quaderno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quaderno, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quaderno
provider_slug: quaderno
slug: quaderno-domain-security
source_filename: quaderno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quaderno.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:36:45 2027 GMT\n  hsts: false\n- host: developers.quaderno.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:43:56 2027 GMT\n  hsts: false\n- host: account_name.quadernoapp.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''account_nam'\n  hsts: null\ndomains:\n- domain: quaderno.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: quadernoapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quaderno/security/quaderno-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Tax Compliance
- Sales Tax
- VAT
- Invoicing
- Billing
- Fintech
- Tax
---
