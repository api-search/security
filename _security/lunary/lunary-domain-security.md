---
api_specs:
- filename: lunary-analytics-api-openapi.yml
  format: yaml
  label: Lunary Analytics API
  slug: lunary-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-analytics-api-openapi.yml
- filename: lunary-checklists-api-openapi.yml
  format: yaml
  label: Lunary Checklists API
  slug: lunary-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-checklists-api-openapi.yml
- filename: lunary-datasets-api-openapi.yml
  format: yaml
  label: Lunary Datasets API
  slug: lunary-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-datasets-api-openapi.yml
- filename: lunary-evals-api-openapi.yml
  format: yaml
  label: Lunary Evals API
  slug: lunary-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-evals-api-openapi.yml
- filename: lunary-models-api-openapi.yml
  format: yaml
  label: Lunary Models API
  slug: lunary-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-models-api-openapi.yml
- filename: lunary-playground-api-openapi.yml
  format: yaml
  label: Lunary Playground API
  slug: lunary-playground-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-playground-api-openapi.yml
- filename: lunary-runs-api-openapi.yml
  format: yaml
  label: Lunary Runs API
  slug: lunary-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-runs-api-openapi.yml
- filename: lunary-templates-api-openapi.yml
  format: yaml
  label: Lunary Templates API
  slug: lunary-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-templates-api-openapi.yml
- filename: lunary-testendpoint-api-openapi.yml
  format: yaml
  label: Lunary TestEndpoint API
  slug: lunary-testendpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-testendpoint-api-openapi.yml
- filename: lunary-views-api-openapi.yml
  format: yaml
  label: Lunary Views API
  slug: lunary-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-views-api-openapi.yml
- filename: lunary-audit-logs-api-openapi.yml
  format: yaml
  label: Lunary Audit Logs API
  slug: lunary-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-audit-logs-api-openapi.yml
- filename: lunary-datasets-v2-api-openapi.yml
  format: yaml
  label: Lunary Datasets V2 API
  slug: lunary-datasets-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-datasets-v2-api-openapi.yml
- filename: lunary-external-users-api-openapi.yml
  format: yaml
  label: Lunary External Users API
  slug: lunary-external-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunary/openapi/lunary-external-users-api-openapi.yml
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
  domain: lunary.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 08:04:57 2027 GMT
  host: lunary.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 19:03:48 2027 GMT
  host: docs.lunary.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:21:59 2027 GMT
  host: api.lunary.ai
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
name: Lunary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lunary, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Lunary
provider_slug: lunary
slug: lunary-domain-security
source_filename: lunary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lunary.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:04:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lunary.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:03:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lunary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:21:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lunary.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/lunary/security/lunary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Evaluation
- Observability
- Open Source
- LLM
- Tracing
- Prompts
---
