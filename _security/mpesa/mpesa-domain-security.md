---
api_specs:
- filename: mpesa-account-balance-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Account Balance API
  slug: mpesa-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-account-balance-api-openapi.yml
- filename: mpesa-authorization-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Authorization API
  slug: mpesa-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-authorization-api-openapi.yml
- filename: mpesa-b2c-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) B2C API
  slug: mpesa-b2c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-b2c-api-openapi.yml
- filename: mpesa-c2b-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) C2B API
  slug: mpesa-c2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-c2b-api-openapi.yml
- filename: mpesa-dynamic-qr-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Dynamic QR API
  slug: mpesa-dynamic-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-dynamic-qr-api-openapi.yml
- filename: mpesa-m-pesa-express-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) M-Pesa Express API
  slug: mpesa-m-pesa-express-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-m-pesa-express-api-openapi.yml
- filename: mpesa-reversal-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Reversal API
  slug: mpesa-reversal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-reversal-api-openapi.yml
- filename: mpesa-standing-order-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Standing Order API
  slug: mpesa-standing-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-standing-order-api-openapi.yml
- filename: mpesa-tax-remittance-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Tax Remittance API
  slug: mpesa-tax-remittance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-tax-remittance-api-openapi.yml
- filename: mpesa-transaction-status-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) Transaction Status API
  slug: mpesa-transaction-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-transaction-status-api-openapi.yml
- filename: mpesa-b2-b-api-openapi.yml
  format: yaml
  label: M-Pesa (Safaricom Daraja) B2B API
  slug: mpesa-b2-b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpesa/openapi/mpesa-b2-b-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "globalsign.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: safaricom.co.ke
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
hosts:
- cert_expires: May 26 23:59:59 2027 GMT
  host: developer.safaricom.co.ke
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: api.safaricom.co.ke
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: sandbox.safaricom.co.ke
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: M-Pesa (Safaricom Daraja) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for M-Pesa (Safaricom Daraja), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: M-Pesa (Safaricom Daraja)
provider_slug: mpesa
slug: mpesa-domain-security
source_filename: mpesa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.safaricom.co.ke\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.safaricom.co.ke\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\n- host: sandbox.safaricom.co.ke\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: safaricom.co.ke\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mpesa/security/mpesa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mobile Money
- Payments
- Fintech
- Kenya
- Africa
- M-PESA
---
