---
api_specs:
- filename: fyndiq-articles-api-openapi.yml
  format: yaml
  label: Fyndiq Articles API
  slug: fyndiq-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-articles-api-openapi.yml
- filename: fyndiq-orders-api-openapi.yml
  format: yaml
  label: Fyndiq Orders API
  slug: fyndiq-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-orders-api-openapi.yml
- filename: fyndiq-carrier-codes-api-openapi.yml
  format: yaml
  label: Fyndiq Carrier Codes API
  slug: fyndiq-carrier-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-carrier-codes-api-openapi.yml
- filename: fyndiq-categories-api-openapi.yml
  format: yaml
  label: Fyndiq Categories API
  slug: fyndiq-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-categories-api-openapi.yml
- filename: fyndiq-financial-reports-api-openapi.yml
  format: yaml
  label: Fyndiq Financial Reports API
  slug: fyndiq-financial-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-financial-reports-api-openapi.yml
- filename: fyndiq-health-api-openapi.yml
  format: yaml
  label: Fyndiq Health API
  slug: fyndiq-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-health-api-openapi.yml
- filename: fyndiq-jobs-api-openapi.yml
  format: yaml
  label: Fyndiq Jobs API
  slug: fyndiq-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-jobs-api-openapi.yml
- filename: fyndiq-merchant-api-openapi.yml
  format: yaml
  label: Fyndiq Merchant API
  slug: fyndiq-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-merchant-api-openapi.yml
- filename: fyndiq-sales-funnels-api-openapi.yml
  format: yaml
  label: Fyndiq Sales Funnels API
  slug: fyndiq-sales-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-sales-funnels-api-openapi.yml
- filename: fyndiq-shipping-configurations-api-openapi.yml
  format: yaml
  label: Fyndiq Shipping Configurations API
  slug: fyndiq-shipping-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-shipping-configurations-api-openapi.yml
- filename: fyndiq-statuses-api-openapi.yml
  format: yaml
  label: Fyndiq Statuses API
  slug: fyndiq-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-statuses-api-openapi.yml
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
  domain: fyndiq.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fyndiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - postman
hosts:
- cert_expires: Feb  7 05:41:16 2027 GMT
  host: www.fyndiq.se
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
- cert_expires: Jan 19 23:50:18 2027 GMT
  host: developers.fyndiq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:41:16 2027 GMT
  host: merchants-api.fyndiq.se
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
name: Fyndiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fyndiq, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fyndiq
provider_slug: fyndiq
slug: fyndiq-domain-security
source_filename: fyndiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fyndiq.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:41:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.fyndiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:50:18 2027 GMT\n  hsts: false\n- host: merchants-api.fyndiq.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:41:16 2027 GMT\n  hsts: null\ndomains:\n- domain: fyndiq.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fyndiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fyndiq/security/fyndiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Marketplace
- E-Commerce
- Retail
- Product
- Order
- Sweden
---
