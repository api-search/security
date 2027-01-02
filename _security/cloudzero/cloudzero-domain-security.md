---
api_specs:
- filename: cloudzero-allocation-telemetry-api-openapi.yml
  format: yaml
  label: CloudZero Allocation Telemetry API
  slug: cloudzero-allocation-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-allocation-telemetry-api-openapi.yml
- filename: cloudzero-anycost-api-openapi.yml
  format: yaml
  label: CloudZero AnyCost API
  slug: cloudzero-anycost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-anycost-api-openapi.yml
- filename: cloudzero-billing-api-openapi.yml
  format: yaml
  label: CloudZero Billing API
  slug: cloudzero-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-billing-api-openapi.yml
- filename: cloudzero-budgets-api-openapi.yml
  format: yaml
  label: CloudZero Budgets API
  slug: cloudzero-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-budgets-api-openapi.yml
- filename: cloudzero-insights-api-openapi.yml
  format: yaml
  label: CloudZero Insights API
  slug: cloudzero-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-insights-api-openapi.yml
- filename: cloudzero-unit-metric-telemetry-api-openapi.yml
  format: yaml
  label: CloudZero Unit Metric Telemetry API
  slug: cloudzero-unit-metric-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudzero/openapi/cloudzero-unit-metric-telemetry-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudzero.com
  mta_sts: false
  mx: 7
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
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb 21 21:54:48 2027 GMT
  host: www.cloudzero.com
  hsts: false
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
- cert_expires: May  1 23:59:59 2027 GMT
  host: app.cloudzero.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 04:47:29 2027 GMT
  host: docs.cloudzero.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudZero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudZero, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CloudZero
provider_slug: cloudzero
slug: cloudzero-domain-security
source_filename: cloudzero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudzero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:54:48 2027 GMT\n  hsts: false\n- host: app.cloudzero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloudzero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 04:47:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudzero.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudzero/security/cloudzero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Budgets
- Cloud Cost Management
- Cost Allocation
- Cost Optimization
- FinOps
- Telemetry
- Unit Economics
---
