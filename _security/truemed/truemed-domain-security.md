---
api_specs:
- filename: truemed-disputes-api-openapi.yml
  format: yaml
  label: Truemed Disputes API
  slug: truemed-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-disputes-api-openapi.yml
- filename: truemed-eligibility-api-openapi.yml
  format: yaml
  label: Truemed Eligibility API
  slug: truemed-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-eligibility-api-openapi.yml
- filename: truemed-files-api-openapi.yml
  format: yaml
  label: Truemed Files API
  slug: truemed-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-files-api-openapi.yml
- filename: truemed-paymentsessions-api-openapi.yml
  format: yaml
  label: Truemed Payment Sessions API
  slug: truemed-paymentsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-paymentsessions-api-openapi.yml
- filename: truemed-paymenttokens-api-openapi.yml
  format: yaml
  label: Truemed Payment Tokens API
  slug: truemed-paymenttokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-paymenttokens-api-openapi.yml
- filename: truemed-qualificationsessions-api-openapi.yml
  format: yaml
  label: Truemed Qualification Sessions API
  slug: truemed-qualificationsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-qualificationsessions-api-openapi.yml
- filename: truemed-reconciliations-api-openapi.yml
  format: yaml
  label: Truemed Reconciliations API
  slug: truemed-reconciliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-reconciliations-api-openapi.yml
- filename: truemed-product-catalog-api-openapi.yml
  format: yaml
  label: Truemed Product Catalog API
  slug: truemed-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-product-catalog-api-openapi.yml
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
  domain: truemed.com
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
hosts:
- cert_expires: Jan 23 01:49:43 2027 GMT
  host: truemed.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:50:49 2027 GMT
  host: developers.truemed.com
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
- cert_expires: Mar  9 23:59:17 2027 GMT
  host: api.truemed.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truemed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truemed, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Truemed
provider_slug: truemed
slug: truemed-domain-security
source_filename: truemed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truemed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.truemed.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:50:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.truemed.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: truemed.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truemed/security/truemed-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Fintech
- HSA
- FSA
- Payments
---
