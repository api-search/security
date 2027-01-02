---
api_specs:
- filename: qliro-backwardscompatibilitycheck-api-openapi.yml
  format: yaml
  label: Qliro Backwards Compatibility Check API
  slug: qliro-backwardscompatibilitycheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-backwardscompatibilitycheck-api-openapi.yml
- filename: qliro-creditcheckinformation-api-openapi.yml
  format: yaml
  label: Qliro Credit Check Information API
  slug: qliro-creditcheckinformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-creditcheckinformation-api-openapi.yml
- filename: qliro-instore-api-openapi.yml
  format: yaml
  label: Qliro In Store API
  slug: qliro-instore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-instore-api-openapi.yml
- filename: qliro-merchantcreditcard-api-openapi.yml
  format: yaml
  label: Qliro Merchant Credit Card API
  slug: qliro-merchantcreditcard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-merchantcreditcard-api-openapi.yml
- filename: qliro-paymentoptions-api-openapi.yml
  format: yaml
  label: Qliro Payment Options API
  slug: qliro-paymentoptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-paymentoptions-api-openapi.yml
- filename: qliro-paymentwidget-api-openapi.yml
  format: yaml
  label: Qliro Payment Widget API
  slug: qliro-paymentwidget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-paymentwidget-api-openapi.yml
- filename: qliro-upsell-api-openapi.yml
  format: yaml
  label: Qliro Upsell API
  slug: qliro-upsell-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qliro/openapi/qliro-upsell-api-openapi.yml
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
  domain: qliro.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qit.nu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 03:36:45 2027 GMT
  host: qliro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 10 11:11:48 2027 GMT
  host: pago.qit.nu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qliro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qliro, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Qliro
provider_slug: qliro
slug: qliro-domain-security
source_filename: qliro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qliro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:36:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pago.qit.nu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 11:11:48 2027 GMT\n  hsts: null\ndomains:\n- domain: qliro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: qit.nu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qliro/security/qliro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Buy Now Pay Later
- E-Commerce
---
