---
api_specs:
- filename: upward-financial-accounts-api-openapi.yml
  format: yaml
  label: Upward Financial Accounts API
  slug: upward-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-accounts-api-openapi.yml
- filename: upward-financial-auth-api-openapi.yml
  format: yaml
  label: Upward Financial Auth API
  slug: upward-financial-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-auth-api-openapi.yml
- filename: upward-financial-billreporting-api-openapi.yml
  format: yaml
  label: Upward Financial Bill Reporting API
  slug: upward-financial-billreporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-billreporting-api-openapi.yml
- filename: upward-financial-billswitch-api-openapi.yml
  format: yaml
  label: Upward Financial Bill Switch API
  slug: upward-financial-billswitch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-billswitch-api-openapi.yml
- filename: upward-financial-cbaas-api-openapi.yml
  format: yaml
  label: Upward Financial Cbaas API
  slug: upward-financial-cbaas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-cbaas-api-openapi.yml
- filename: upward-financial-consumers-api-openapi.yml
  format: yaml
  label: Upward Financial Consumers API
  slug: upward-financial-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-consumers-api-openapi.yml
- filename: upward-financial-creditinsights-api-openapi.yml
  format: yaml
  label: Upward Financial Credit Insights API
  slug: upward-financial-creditinsights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-creditinsights-api-openapi.yml
- filename: upward-financial-onboarding-api-openapi.yml
  format: yaml
  label: Upward Financial Onboarding API
  slug: upward-financial-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-onboarding-api-openapi.yml
- filename: upward-financial-partners-api-openapi.yml
  format: yaml
  label: Upward Financial Partners API
  slug: upward-financial-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-partners-api-openapi.yml
- filename: upward-financial-payments-api-openapi.yml
  format: yaml
  label: Upward Financial Payments API
  slug: upward-financial-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-payments-api-openapi.yml
- filename: upward-financial-plaid-api-openapi.yml
  format: yaml
  label: Upward Financial Plaid API
  slug: upward-financial-plaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-plaid-api-openapi.yml
- filename: upward-financial-rewards-api-openapi.yml
  format: yaml
  label: Upward Financial Rewards API
  slug: upward-financial-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-rewards-api-openapi.yml
- filename: upward-financial-simulations-api-openapi.yml
  format: yaml
  label: Upward Financial Simulations API
  slug: upward-financial-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-simulations-api-openapi.yml
- filename: upward-financial-statements-api-openapi.yml
  format: yaml
  label: Upward Financial Statements API
  slug: upward-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-statements-api-openapi.yml
- filename: upward-financial-webhooks-api-openapi.yml
  format: yaml
  label: Upward Financial Webhooks API
  slug: upward-financial-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-webhooks-api-openapi.yml
- filename: upward-financial-bill-payments-api-openapi.yml
  format: yaml
  label: Upward Financial Bill Payments API
  slug: upward-financial-bill-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-bill-payments-api-openapi.yml
- filename: upward-financial-payment-cards-api-openapi.yml
  format: yaml
  label: Upward Financial Payment Cards API
  slug: upward-financial-payment-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upward-financial/openapi/upward-financial-payment-cards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upwardli.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - microsoft
  - slack
hosts:
- cert_expires: Jan 24 01:00:22 2027 GMT
  host: upwardli.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 17:23:59 2027 GMT
  host: developers.upwardli.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 14 09:38:00 2027 GMT
  host: api.upwardli.com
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
name: Upward Financial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upward Financial, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Upward Financial
provider_slug: upward-financial
slug: upward-financial-domain-security
source_filename: upward-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upwardli.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:00:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.upwardli.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:23:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.upwardli.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:38:00 2027 GMT\n  hsts: null\ndomains:\n- domain: upwardli.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upward-financial/security/upward-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Credit
- Credit Building
- Payments
- Cards
- Embedded Finance
- Bill Pay
- Banking
- KYC
---
