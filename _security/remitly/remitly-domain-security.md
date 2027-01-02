---
api_specs:
- filename: remitly-payouts-openapi-generated.yml
  format: yaml
  label: Remitly Payouts API Payee accounts A Remitly account for each payee. Payees register for API
  slug: payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-payouts-openapi-generated.yml
- filename: remitly-transfers-openapi-generated.yml
  format: yaml
  label: Remitly Transfers API Direct transfers Cross-border sending inside your product. You col API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-transfers-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "Digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@remitly.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: remitly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.remitly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 15:23:03 2027 GMT
  host: developer.remitly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 01:16:51 2027 GMT
  host: api.business.remitly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Remitly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remitly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Remitly
provider_slug: remitly
slug: remitly-domain-security
source_filename: remitly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.remitly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.remitly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 15:23:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.business.remitly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 01:16:51 2027 GMT\n  hsts: null\ndomains:\n- domain: remitly.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"Digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@remitly.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n\
  \  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remitly/security/remitly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Money Transfer
- Remittances
- Cross-Border Payments
- Payments
- Financial Services
---
