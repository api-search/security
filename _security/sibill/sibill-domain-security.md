---
api_specs:
- filename: sibill-account-api-openapi.yml
  format: yaml
  label: Sibill Account API
  slug: sibill-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-account-api-openapi.yml
- filename: sibill-category-api-openapi.yml
  format: yaml
  label: Sibill Category API
  slug: sibill-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-category-api-openapi.yml
- filename: sibill-company-api-openapi.yml
  format: yaml
  label: Sibill Company API
  slug: sibill-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-company-api-openapi.yml
- filename: sibill-counterpart-api-openapi.yml
  format: yaml
  label: Sibill Counterpart API
  slug: sibill-counterpart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-counterpart-api-openapi.yml
- filename: sibill-document-api-openapi.yml
  format: yaml
  label: Sibill Document API
  slug: sibill-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-document-api-openapi.yml
- filename: sibill-documentsectional-api-openapi.yml
  format: yaml
  label: Sibill DocumentSectional API
  slug: sibill-documentsectional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-documentsectional-api-openapi.yml
- filename: sibill-flow-api-openapi.yml
  format: yaml
  label: Sibill Flow API
  slug: sibill-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-flow-api-openapi.yml
- filename: sibill-payment-api-openapi.yml
  format: yaml
  label: Sibill Payment API
  slug: sibill-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-payment-api-openapi.yml
- filename: sibill-product-api-openapi.yml
  format: yaml
  label: Sibill Product API
  slug: sibill-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-product-api-openapi.yml
- filename: sibill-reconciliation-api-openapi.yml
  format: yaml
  label: Sibill Reconciliation API
  slug: sibill-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-reconciliation-api-openapi.yml
- filename: sibill-subcategory-api-openapi.yml
  format: yaml
  label: Sibill Subcategory API
  slug: sibill-subcategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-subcategory-api-openapi.yml
- filename: sibill-transaction-api-openapi.yml
  format: yaml
  label: Sibill Transaction API
  slug: sibill-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-transaction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sibill.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - slack
hosts:
- cert_expires: Feb 20 08:31:52 2027 GMT
  host: sibill.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 12:28:31 2027 GMT
  host: docs.sibill.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 12:28:31 2027 GMT
  host: integration.sibill.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sibill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sibill, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sibill
provider_slug: sibill
slug: sibill-domain-security
source_filename: sibill-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sibill.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:31:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.sibill.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:28:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: integration.sibill.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:28:31 2027 GMT\n  hsts: null\ndomains:\n- domain: sibill.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sibill/security/sibill-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Invoicing
- Payments
- Reconciliation
- Accounting
- Banking
- Small Business
- Open Banking
- E-Invoicing
- Italy
---
