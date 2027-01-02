---
api_specs:
- filename: kredivo-calculator-api-openapi.yml
  format: yaml
  label: Kredivo Calculator API
  slug: kredivo-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kredivo/openapi/kredivo-calculator-api-openapi.yml
- filename: kredivo-checkout-api-openapi.yml
  format: yaml
  label: Kredivo Checkout API
  slug: kredivo-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kredivo/openapi/kredivo-checkout-api-openapi.yml
- filename: kredivo-confirmation-api-openapi.yml
  format: yaml
  label: Kredivo Confirmation API
  slug: kredivo-confirmation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kredivo/openapi/kredivo-confirmation-api-openapi.yml
- filename: kredivo-tokenization-api-openapi.yml
  format: yaml
  label: Kredivo Tokenization API
  slug: kredivo-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kredivo/openapi/kredivo-tokenization-api-openapi.yml
- filename: kredivo-transactions-api-openapi.yml
  format: yaml
  label: Kredivo Transactions API
  slug: kredivo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kredivo/openapi/kredivo-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finaccel.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - postman
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kredivo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - google
hosts:
- cert_expires: Mar  9 09:18:41 2027 GMT
  host: finaccel.co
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
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: doc.kredivo.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: sandbox.kredivo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kredivo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kredivo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kredivo
provider_slug: kredivo
slug: kredivo-domain-security
source_filename: kredivo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finaccel.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:18:41 2027 GMT\n  hsts: null\n- host: doc.kredivo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\n- host: sandbox.kredivo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: finaccel.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - postman\n  - slack\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kredivo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kredivo/security/kredivo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Buy Now Pay Later
- Lending
- Consumer Credit
- Checkout
- Fintech
- E-Commerce
- Indonesia
- Southeast Asia
- Financial Services
---
