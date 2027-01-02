---
api_specs:
- filename: doola-annual-report-filing-api-openapi.yml
  format: yaml
  label: Doola Annual Report Filing API
  slug: doola-annual-report-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-annual-report-filing-api-openapi.yml
- filename: doola-companies-api-openapi.yml
  format: yaml
  label: Doola Companies API
  slug: doola-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-companies-api-openapi.yml
- filename: doola-compliance-api-openapi.yml
  format: yaml
  label: Doola Compliance API
  slug: doola-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-compliance-api-openapi.yml
- filename: doola-customer-sessions-api-openapi.yml
  format: yaml
  label: Doola Customer sessions API
  slug: doola-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customer-sessions-api-openapi.yml
- filename: doola-customers-api-openapi.yml
  format: yaml
  label: Doola Customers API
  slug: doola-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customers-api-openapi.yml
- filename: doola-documents-api-openapi.yml
  format: yaml
  label: Doola Documents API
  slug: doola-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-documents-api-openapi.yml
- filename: doola-itin-api-openapi.yml
  format: yaml
  label: Doola ITIN API
  slug: doola-itin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-itin-api-openapi.yml
- filename: doola-playground-sandbox-only-api-openapi.yml
  format: yaml
  label: Doola Playground (sandbox only) API
  slug: doola-playground-sandbox-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-playground-sandbox-only-api-openapi.yml
- filename: doola-reference-data-api-openapi.yml
  format: yaml
  label: Doola Reference data API
  slug: doola-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-reference-data-api-openapi.yml
- filename: doola-required-actions-api-openapi.yml
  format: yaml
  label: Doola Required Actions API
  slug: doola-required-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-required-actions-api-openapi.yml
- filename: doola-sdk-api-openapi.yml
  format: yaml
  label: Doola SDK API
  slug: doola-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-sdk-api-openapi.yml
- filename: doola-signatures-api-openapi.yml
  format: yaml
  label: Doola Signatures API
  slug: doola-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-signatures-api-openapi.yml
- filename: doola-tax-filing-api-openapi.yml
  format: yaml
  label: Doola Tax Filing API
  slug: doola-tax-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-tax-filing-api-openapi.yml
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
  domain: doola.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - postman
  - stripe
hosts:
- cert_expires: Mar  3 22:08:53 2027 GMT
  host: www.doola.com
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
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.test.doola.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.doola.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Doola Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doola, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Doola
provider_slug: doola
slug: doola-domain-security
source_filename: doola-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doola.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:08:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.test.doola.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\n- host: api.doola.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: doola.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doola/security/doola-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Formation
- Tax
- Bookkeeping
- Analytics
- AI Co‑founder
- Compliance
- Business Services
- US Business
---
