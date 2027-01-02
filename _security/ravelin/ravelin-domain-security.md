---
api_specs:
- filename: ravelin-3d-secure-api-openapi.yml
  format: yaml
  label: Ravelin 3D Secure API
  slug: ravelin-3d-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-3d-secure-api-openapi.yml
- filename: ravelin-authentication-api-openapi.yml
  format: yaml
  label: Ravelin Authentication API
  slug: ravelin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-authentication-api-openapi.yml
- filename: ravelin-checkout-api-openapi.yml
  format: yaml
  label: Ravelin Checkout API
  slug: ravelin-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-checkout-api-openapi.yml
- filename: ravelin-connect-api-openapi.yml
  format: yaml
  label: Ravelin Connect API
  slug: ravelin-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-connect-api-openapi.yml
- filename: ravelin-customer-api-openapi.yml
  format: yaml
  label: Ravelin Customer API
  slug: ravelin-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-customer-api-openapi.yml
- filename: ravelin-disputes-api-openapi.yml
  format: yaml
  label: Ravelin Disputes API
  slug: ravelin-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-disputes-api-openapi.yml
- filename: ravelin-payouts-api-openapi.yml
  format: yaml
  label: Ravelin Payouts API
  slug: ravelin-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-payouts-api-openapi.yml
- filename: ravelin-refunds-api-openapi.yml
  format: yaml
  label: Ravelin Refunds API
  slug: ravelin-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-refunds-api-openapi.yml
- filename: ravelin-supplier-api-openapi.yml
  format: yaml
  label: Ravelin Supplier API
  slug: ravelin-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-supplier-api-openapi.yml
- filename: ravelin-transactions-api-openapi.yml
  format: yaml
  label: Ravelin Transactions API
  slug: ravelin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-transactions-api-openapi.yml
- filename: ravelin-vouchers-api-openapi.yml
  format: yaml
  label: Ravelin Vouchers API
  slug: ravelin-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravelin/openapi/ravelin-vouchers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ravelin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  6 11:24:00 2027 GMT
  host: www.ravelin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 22:47:04 2027 GMT
  host: developer.ravelin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.ravelin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ravelin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ravelin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ravelin
provider_slug: ravelin
slug: ravelin-domain-security
source_filename: ravelin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ravelin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:24:00 2027 GMT\n  hsts: false\n- host: developer.ravelin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:47:04 2027 GMT\n  hsts: false\n- host: api.ravelin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ravelin.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ravelin/security/ravelin-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Fraud Prevention
- Chargeback Prevention
- Account Takeover
- 3D Secure
- Risk Scoring
- Payments
- Machine Learning
---
