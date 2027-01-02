---
api_specs:
- filename: r2-callbacks-api-openapi.yml
  format: yaml
  label: R2 Callbacks API
  slug: r2-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-callbacks-api-openapi.yml
- filename: r2-collections-api-openapi.yml
  format: yaml
  label: R2 Collections API
  slug: r2-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-collections-api-openapi.yml
- filename: r2-events-api-openapi.yml
  format: yaml
  label: R2 Events API
  slug: r2-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-events-api-openapi.yml
- filename: r2-financings-api-openapi.yml
  format: yaml
  label: R2 Financings API
  slug: r2-financings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-financings-api-openapi.yml
- filename: r2-merchants-api-openapi.yml
  format: yaml
  label: R2 Merchants API
  slug: r2-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-merchants-api-openapi.yml
- filename: r2-payments-api-openapi.yml
  format: yaml
  label: R2 Payments API
  slug: r2-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-payments-api-openapi.yml
- filename: r2-sandbox-api-openapi.yml
  format: yaml
  label: R2 Sandbox API
  slug: r2-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-sandbox-api-openapi.yml
- filename: r2-transactions-api-openapi.yml
  format: yaml
  label: R2 Transactions API
  slug: r2-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/r2/openapi/r2-transactions-api-openapi.yml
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
  domain: r2.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 30 02:34:22 2027 GMT
  host: r2.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: r2-api-docs.readme.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: gateway-dev.r2capital.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: R2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for R2, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: R2
provider_slug: r2
slug: r2-domain-security
source_filename: r2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: r2.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:34:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: r2-api-docs.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: gateway-dev.r2capital.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: r2.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/r2/security/r2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Embedded Finance
- Lending
- Payments
- Fintech
- Latin America
- Revenue-Based Financing
- Webhook
---
