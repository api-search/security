---
api_specs:
- filename: tabby-checkout-api-openapi.yml
  format: yaml
  label: Tabby Checkout API
  slug: tabby-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby/openapi/tabby-checkout-api-openapi.yml
- filename: tabby-disputes-api-openapi.yml
  format: yaml
  label: Tabby Disputes API
  slug: tabby-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby/openapi/tabby-disputes-api-openapi.yml
- filename: tabby-payments-api-openapi.yml
  format: yaml
  label: Tabby Payments API
  slug: tabby-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby/openapi/tabby-payments-api-openapi.yml
- filename: tabby-webhooks-api-openapi.yml
  format: yaml
  label: Tabby Webhooks API
  slug: tabby-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby/openapi/tabby-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tabby.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: tabby.ai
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
- cert_expires: Jan 29 08:07:09 2027 GMT
  host: docs.tabby.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.tabby.ai
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tabby Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tabby, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tabby
provider_slug: tabby
slug: tabby-domain-security
source_filename: tabby-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tabby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tabby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:07:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tabby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tabby.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabby/security/tabby-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Buy Now Pay Later
- Consumer Finance
- E-Commerce
- Fintech
- Installments
- MENA
- Payments
- Saudi Arabia
- United Arab Emirates
- A2A
---
