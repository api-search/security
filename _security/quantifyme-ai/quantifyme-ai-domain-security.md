---
api_specs:
- filename: quantifyme-ai-ai-agents-api-openapi.yml
  format: yaml
  label: QuantifyMe AI agents API
  slug: quantifyme-ai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-ai-agents-api-openapi.yml
- filename: quantifyme-ai-auth-api-openapi.yml
  format: yaml
  label: QuantifyMe Auth API
  slug: quantifyme-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-auth-api-openapi.yml
- filename: quantifyme-ai-community-api-openapi.yml
  format: yaml
  label: QuantifyMe Community API
  slug: quantifyme-ai-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-community-api-openapi.yml
- filename: quantifyme-ai-data-api-openapi.yml
  format: yaml
  label: QuantifyMe Data API
  slug: quantifyme-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-data-api-openapi.yml
- filename: quantifyme-ai-deploy-api-openapi.yml
  format: yaml
  label: QuantifyMe Deploy API
  slug: quantifyme-ai-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-deploy-api-openapi.yml
- filename: quantifyme-ai-discovery-api-openapi.yml
  format: yaml
  label: QuantifyMe Discovery API
  slug: quantifyme-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-discovery-api-openapi.yml
- filename: quantifyme-ai-models-api-openapi.yml
  format: yaml
  label: QuantifyMe Models API
  slug: quantifyme-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-models-api-openapi.yml
- filename: quantifyme-ai-prediction-api-openapi.yml
  format: yaml
  label: QuantifyMe Prediction API
  slug: quantifyme-ai-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-prediction-api-openapi.yml
- filename: quantifyme-ai-strategy-api-openapi.yml
  format: yaml
  label: QuantifyMe Strategy API
  slug: quantifyme-ai-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-strategy-api-openapi.yml
- filename: quantifyme-ai-training-api-openapi.yml
  format: yaml
  label: QuantifyMe Training API
  slug: quantifyme-ai-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-training-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quantifyme.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 13:58:02 2027 GMT
  host: quantifyme.ai
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:58:02 2027 GMT
  host: api.quantifyme.ai
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: QuantifyMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuantifyMe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QuantifyMe
provider_slug: quantifyme-ai
slug: quantifyme-ai-domain-security
source_filename: quantifyme-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantifyme.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.quantifyme.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: quantifyme.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantifyme-ai/security/quantifyme-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Trading
- Foreign Exchange
- Cryptocurrency
- Platform
---
