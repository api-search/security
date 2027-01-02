---
api_specs:
- filename: ziina-account-api-openapi.yml
  format: yaml
  label: Ziina Account API
  slug: ziina-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-account-api-openapi.yml
- filename: ziina-log-api-openapi.yml
  format: yaml
  label: Ziina Log API
  slug: ziina-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-log-api-openapi.yml
- filename: ziina-paymentintent-api-openapi.yml
  format: yaml
  label: Ziina PaymentIntent API
  slug: ziina-paymentintent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-paymentintent-api-openapi.yml
- filename: ziina-refund-api-openapi.yml
  format: yaml
  label: Ziina Refund API
  slug: ziina-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-refund-api-openapi.yml
- filename: ziina-transfer-api-openapi.yml
  format: yaml
  label: Ziina Transfer API
  slug: ziina-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-transfer-api-openapi.yml
- filename: ziina-webhook-api-openapi.yml
  format: yaml
  label: Ziina Webhook API
  slug: ziina-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-webhook-api-openapi.yml
- filename: ziina-health-check-api-openapi.yml
  format: yaml
  label: Ziina Health Check API
  slug: ziina-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ziina.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Mar 14 07:04:19 2027 GMT
  host: ziina.com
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
- cert_expires: Mar  1 10:44:07 2027 GMT
  host: docs.ziina.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 08:40:12 2027 GMT
  host: api-v2.ziina.com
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
name: Ziina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ziina, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ziina
provider_slug: ziina
slug: ziina-domain-security
source_filename: ziina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ziina.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:04:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ziina.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-v2.ziina.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:40:12 2027 GMT\n  hsts: null\ndomains:\n- domain: ziina.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ziina/security/ziina-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Fintech
- United Arab Emirates
- MENA
- Money Transfer
- Wallets
---
