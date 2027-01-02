---
api_specs:
- filename: scalapay-instore-api-openapi.yml
  format: yaml
  label: Scalapay Instore API
  slug: scalapay-instore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalapay/openapi/scalapay-instore-api-openapi.yml
- filename: scalapay-orders-api-openapi.yml
  format: yaml
  label: Scalapay Orders API
  slug: scalapay-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalapay/openapi/scalapay-orders-api-openapi.yml
- filename: scalapay-reporting-api-openapi.yml
  format: yaml
  label: Scalapay Reporting API
  slug: scalapay-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalapay/openapi/scalapay-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scalapay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: www.scalapay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 18:30:43 2027 GMT
  host: developers.scalapay.com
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
- cert_expires: Jun 14 00:08:10 2027 GMT
  host: api.scalapay.com
  hsts: true
  hsts_max_age: 63072000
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
name: Scalapay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scalapay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Scalapay
provider_slug: scalapay
slug: scalapay-domain-security
source_filename: scalapay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scalapay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: false\n- host: developers.scalapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:30:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.scalapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 00:08:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scalapay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalapay/security/scalapay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Buy Now Pay Later
- Instalments
- E-Commerce
- Checkout
- Financial Services
- Point-of-Sale
- Reconciliation
- Europe
- Company
---
