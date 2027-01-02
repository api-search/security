---
api_specs:
- filename: paytrail-payment-reports-api-openapi.yml
  format: yaml
  label: Paytrail payment reports API
  slug: paytrail-payment-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-payment-reports-api-openapi.yml
- filename: paytrail-payments-api-openapi.yml
  format: yaml
  label: Paytrail Payments API
  slug: paytrail-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-payments-api-openapi.yml
- filename: paytrail-providers-api-openapi.yml
  format: yaml
  label: Paytrail Providers API
  slug: paytrail-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-providers-api-openapi.yml
- filename: paytrail-settlements-api-openapi.yml
  format: yaml
  label: Paytrail Settlements API
  slug: paytrail-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-settlements-api-openapi.yml
- filename: paytrail-token-payments-api-openapi.yml
  format: yaml
  label: Paytrail token payments API
  slug: paytrail-token-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-token-payments-api-openapi.yml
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
  domain: paytrail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Mar  5 09:26:49 2027 GMT
  host: paytrail.com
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
- cert_expires: Jan 17 05:48:47 2027 GMT
  host: docs.paytrail.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 11:00:24 2027 GMT
  host: services.paytrail.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paytrail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paytrail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Paytrail
provider_slug: paytrail
slug: paytrail-domain-security
source_filename: paytrail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paytrail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 09:26:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.paytrail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:48:47 2027 GMT\n  hsts: false\n- host: services.paytrail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 11:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: paytrail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paytrail/security/paytrail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- E-Commerce
- Omnichannel
- Finland
---
