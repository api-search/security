---
api_specs:
- filename: earnipay-app-api-openapi.yml
  format: yaml
  label: Earnipay App API
  slug: earnipay-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-app-api-openapi.yml
- filename: earnipay-app-provider-api-openapi.yml
  format: yaml
  label: Earnipay APP Provider API
  slug: earnipay-app-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-app-provider-api-openapi.yml
- filename: earnipay-authentication-api-openapi.yml
  format: yaml
  label: Earnipay Authentication API
  slug: earnipay-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-authentication-api-openapi.yml
- filename: earnipay-bank-api-openapi.yml
  format: yaml
  label: Earnipay Bank API
  slug: earnipay-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-bank-api-openapi.yml
- filename: earnipay-business-api-openapi.yml
  format: yaml
  label: Earnipay Business API
  slug: earnipay-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-business-api-openapi.yml
- filename: earnipay-customers-api-openapi.yml
  format: yaml
  label: Earnipay Customers API
  slug: earnipay-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-customers-api-openapi.yml
- filename: earnipay-invoices-api-openapi.yml
  format: yaml
  label: Earnipay Invoices API
  slug: earnipay-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-invoices-api-openapi.yml
- filename: earnipay-irn-generator-api-openapi.yml
  format: yaml
  label: Earnipay IRN Generator API
  slug: earnipay-irn-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-irn-generator-api-openapi.yml
- filename: earnipay-payment-details-api-openapi.yml
  format: yaml
  label: Earnipay Payment Details API
  slug: earnipay-payment-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-payment-details-api-openapi.yml
- filename: earnipay-products-api-openapi.yml
  format: yaml
  label: Earnipay Products API
  slug: earnipay-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-products-api-openapi.yml
- filename: earnipay-qr-code-generator-api-openapi.yml
  format: yaml
  label: Earnipay QR Code Generator API
  slug: earnipay-qr-code-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-qr-code-generator-api-openapi.yml
- filename: earnipay-team-api-openapi.yml
  format: yaml
  label: Earnipay Team API
  slug: earnipay-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-team-api-openapi.yml
- filename: earnipay-users-api-openapi.yml
  format: yaml
  label: Earnipay Users API
  slug: earnipay-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earnipay/openapi/earnipay-users-api-openapi.yml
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
  domain: earnipay.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 29 00:13:39 2027 GMT
  host: earnipay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 15:26:17 2027 GMT
  host: docs.earnipay.com
  hsts: null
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
- cert_expires: Mar  3 21:21:47 2027 GMT
  host: e-invoicing.earnipay.com
  hsts: null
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
name: Earnipay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Earnipay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Earnipay
provider_slug: earnipay
slug: earnipay-domain-security
source_filename: earnipay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: earnipay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:13:39 2027 GMT\n  hsts: false\n- host: docs.earnipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:26:17 2027 GMT\n  hsts: null\n- host: e-invoicing.earnipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:21:47 2027 GMT\n  hsts: null\ndomains:\n- domain: earnipay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/earnipay/security/earnipay-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Invoicing
- Invoicing
- FIRS
- NRS
- Tax
- Compliance
- Fintech
- Nigeria
- Payments
- Financial Services
---
