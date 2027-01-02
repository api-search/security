---
api_specs:
- filename: payplug-cards-api-openapi.yml
  format: yaml
  label: PayPlug Cards API
  slug: payplug-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payplug/openapi/payplug-cards-api-openapi.yml
- filename: payplug-installment-plans-api-openapi.yml
  format: yaml
  label: PayPlug Installment Plans API
  slug: payplug-installment-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payplug/openapi/payplug-installment-plans-api-openapi.yml
- filename: payplug-payments-api-openapi.yml
  format: yaml
  label: PayPlug Payments API
  slug: payplug-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payplug/openapi/payplug-payments-api-openapi.yml
- filename: payplug-payplug-api-api-openapi.yml
  format: yaml
  label: PayPlug PayPlug API
  slug: payplug-payplug-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payplug/openapi/payplug-payplug-api-api-openapi.yml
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
  dnssec_validated: true
  domain: payplug.com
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
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 16:13:25 2027 GMT
  host: www.payplug.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: docs.payplug.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 28 16:13:25 2027 GMT
  host: api.payplug.com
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
name: PayPlug Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayPlug, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PayPlug
provider_slug: payplug
slug: payplug-domain-security
source_filename: payplug-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.payplug.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:13:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.payplug.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.payplug.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:13:25 2027 GMT\n  hsts: null\ndomains:\n- domain: payplug.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payplug/security/payplug-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
