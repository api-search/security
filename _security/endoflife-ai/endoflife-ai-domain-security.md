---
api_specs:
- filename: endoflife-ai-alerts-api-openapi.yml
  format: yaml
  label: endoflife.ai Alerts API
  slug: endoflife-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-alerts-api-openapi.yml
- filename: endoflife-ai-badge-api-openapi.yml
  format: yaml
  label: endoflife.ai Badge API
  slug: endoflife-ai-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-badge-api-openapi.yml
- filename: endoflife-ai-batch-api-openapi.yml
  format: yaml
  label: endoflife.ai Batch API
  slug: endoflife-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-batch-api-openapi.yml
- filename: endoflife-ai-endoflife-ai-api-api-openapi.yml
  format: yaml
  label: endoflife.ai Endoflife.ai API
  slug: endoflife-ai-endoflife-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-endoflife-ai-api-api-openapi.yml
- filename: endoflife-ai-keys-api-openapi.yml
  format: yaml
  label: endoflife.ai Keys API
  slug: endoflife-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-keys-api-openapi.yml
- filename: endoflife-ai-metrics-api-openapi.yml
  format: yaml
  label: endoflife.ai Metrics API
  slug: endoflife-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-metrics-api-openapi.yml
- filename: endoflife-ai-openapi-json-api-openapi.yml
  format: yaml
  label: endoflife.ai Openapi.json API
  slug: endoflife-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-openapi-json-api-openapi.yml
- filename: endoflife-ai-product-api-openapi.yml
  format: yaml
  label: endoflife.ai Product API
  slug: endoflife-ai-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-product-api-openapi.yml
- filename: endoflife-ai-products-api-openapi.yml
  format: yaml
  label: endoflife.ai Products API
  slug: endoflife-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-products-api-openapi.yml
- filename: endoflife-ai-sbom-api-openapi.yml
  format: yaml
  label: endoflife.ai Sbom API
  slug: endoflife-ai-sbom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-sbom-api-openapi.yml
- filename: endoflife-ai-score-api-openapi.yml
  format: yaml
  label: endoflife.ai Score API
  slug: endoflife-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-score-api-openapi.yml
- filename: endoflife-ai-status-api-openapi.yml
  format: yaml
  label: endoflife.ai Status API
  slug: endoflife-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endoflife-ai/openapi/endoflife-ai-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: endoflife.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  8 23:03:17 2027 GMT
  host: endoflife.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:03:17 2027 GMT
  host: api.endoflife.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: endoflife.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for endoflife.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: endoflife.ai
provider_slug: endoflife-ai
slug: endoflife-ai-domain-security
source_filename: endoflife-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: endoflife.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.endoflife.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:03:17 2027 GMT\n  hsts: false\ndomains:\n- domain: endoflife.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/endoflife-ai/security/endoflife-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software
- Lifecycle
- Risk Management
- Open Data
- Free
---
