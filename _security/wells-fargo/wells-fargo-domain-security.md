---
api_specs:
- filename: wells-fargo-ach-payments-api-openapi.yml
  format: yaml
  label: Wells Fargo ACH Payments API
  slug: ach-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-ach-payments-api-openapi.yml
- filename: wells-fargo-payment-batches-api-openapi.yml
  format: yaml
  label: wells-fargo Payment Batches API
  slug: wells-fargo-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-payment-batches-api-openapi.yml
- filename: wells-fargo-payment-returns-api-openapi.yml
  format: yaml
  label: wells-fargo Payment Returns API
  slug: wells-fargo-payment-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-payment-returns-api-openapi.yml
- filename: wells-fargo-payments-api-openapi.yml
  format: yaml
  label: wells-fargo Payments API
  slug: wells-fargo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-payments-api-openapi.yml
- filename: wells-fargo-accounts-api-openapi.yml
  format: yaml
  label: Wells Fargo Accounts API
  slug: wells-fargo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-accounts-api-openapi.yml
- filename: wells-fargo-transactions-api-openapi.yml
  format: yaml
  label: Wells Fargo Transactions API
  slug: wells-fargo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wells-fargo/openapi/wells-fargo-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wellsfargo.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.wellsfargo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: developer.wellsfargo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.wellsfargo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wells Fargo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wells Fargo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wells Fargo
provider_slug: wells-fargo
slug: wells-fargo-domain-security
source_filename: wells-fargo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wellsfargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.wellsfargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wellsfargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wellsfargo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wells-fargo/security/wells-fargo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 100
- Banking
- Consumer Banking
- Finance
- Open Banking
- Payments
---
