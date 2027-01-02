---
api_specs:
- filename: scratchpay-borrower-application-api-openapi.yml
  format: yaml
  label: Scratchpay Borrower application API
  slug: scratchpay-borrower-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scratchpay/openapi/scratchpay-borrower-application-api-openapi.yml
- filename: scratchpay-borrower-application-result-api-openapi.yml
  format: yaml
  label: Scratchpay Borrower application result API
  slug: scratchpay-borrower-application-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scratchpay/openapi/scratchpay-borrower-application-result-api-openapi.yml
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
  dnssec_validated: true
  domain: scratchpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - hubspot
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  8 03:53:50 2027 GMT
  host: scratchpay.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 03:53:50 2027 GMT
  host: staging.scratchpay.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Scratchpay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scratchpay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Scratchpay
provider_slug: scratchpay
slug: scratchpay-domain-security
source_filename: scratchpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scratchpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: staging.scratchpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: scratchpay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/scratchpay/security/scratchpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Financing
- Payments
- Lending
- Veterinary
- Healthcare
- Fintech
- Buy Now Pay Later
- Point-of-Sale
---
