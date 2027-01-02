---
api_specs:
- filename: modelspec-dev-auth-check-api-openapi.yml
  format: yaml
  label: modelspec-dev Auth Check API
  slug: modelspec-dev-auth-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-auth-check-api-openapi.yml
- filename: modelspec-dev-billing-api-openapi.yml
  format: yaml
  label: modelspec-dev Billing API
  slug: modelspec-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-billing-api-openapi.yml
- filename: modelspec-dev-compare-api-openapi.yml
  format: yaml
  label: modelspec-dev Compare API
  slug: modelspec-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-compare-api-openapi.yml
- filename: modelspec-dev-compare-models-api-openapi.yml
  format: yaml
  label: modelspec-dev Compare Models API
  slug: modelspec-dev-compare-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-compare-models-api-openapi.yml
- filename: modelspec-dev-credits-api-openapi.yml
  format: yaml
  label: modelspec-dev Credits API
  slug: modelspec-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-credits-api-openapi.yml
- filename: modelspec-dev-decide-api-openapi.yml
  format: yaml
  label: modelspec-dev Decide API
  slug: modelspec-dev-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-decide-api-openapi.yml
- filename: modelspec-dev-feedback-api-openapi.yml
  format: yaml
  label: modelspec-dev Feedback API
  slug: modelspec-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-feedback-api-openapi.yml
- filename: modelspec-dev-hardware-fit-api-openapi.yml
  format: yaml
  label: modelspec-dev Hardware Fit API
  slug: modelspec-dev-hardware-fit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-hardware-fit-api-openapi.yml
- filename: modelspec-dev-health-api-openapi.yml
  format: yaml
  label: modelspec-dev Health API
  slug: modelspec-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-health-api-openapi.yml
- filename: modelspec-dev-human-status-api-openapi.yml
  format: yaml
  label: modelspec-dev Human Status API
  slug: modelspec-dev-human-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-human-status-api-openapi.yml
- filename: modelspec-dev-policy-check-api-openapi.yml
  format: yaml
  label: modelspec-dev Policy Check API
  slug: modelspec-dev-policy-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-policy-check-api-openapi.yml
- filename: modelspec-dev-rank-api-openapi.yml
  format: yaml
  label: modelspec-dev Rank API
  slug: modelspec-dev-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-rank-api-openapi.yml
- filename: modelspec-dev-signals-api-openapi.yml
  format: yaml
  label: modelspec-dev Signals API
  slug: modelspec-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-signals-api-openapi.yml
- filename: modelspec-dev-visit-token-api-openapi.yml
  format: yaml
  label: modelspec-dev Visit Token API
  slug: modelspec-dev-visit-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-visit-token-api-openapi.yml
- filename: modelspec-dev-vocabulary-api-openapi.yml
  format: yaml
  label: modelspec-dev Vocabulary API
  slug: modelspec-dev-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelspec-dev/openapi/modelspec-dev-vocabulary-api-openapi.yml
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
  domain: modelspec.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 23:30:56 2027 GMT
  host: modelspec.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  6 22:40:40 2027 GMT
  host: api.modelspec.dev
  hsts: null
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
name: modelspec-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for modelspec-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: modelspec-dev
provider_slug: modelspec-dev
slug: modelspec-dev-domain-security
source_filename: modelspec-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modelspec.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.modelspec.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:40:40 2027 GMT\n  hsts: null\ndomains:\n- domain: modelspec.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modelspec-dev/security/modelspec-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Model Selection
- Cost Analysis
---
