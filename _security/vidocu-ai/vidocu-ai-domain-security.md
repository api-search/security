---
api_specs:
- filename: vidocu-ai-ai-recorder-api-openapi.yml
  format: yaml
  label: vidocu-ai AI Recorder API
  slug: vidocu-ai-ai-recorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-ai-recorder-api-openapi.yml
- filename: vidocu-ai-brand-kit-api-openapi.yml
  format: yaml
  label: vidocu-ai Brand Kit API
  slug: vidocu-ai-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-brand-kit-api-openapi.yml
- filename: vidocu-ai-courses-api-openapi.yml
  format: yaml
  label: vidocu-ai Courses API
  slug: vidocu-ai-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-courses-api-openapi.yml
- filename: vidocu-ai-governance-api-openapi.yml
  format: yaml
  label: vidocu-ai Governance API
  slug: vidocu-ai-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-governance-api-openapi.yml
- filename: vidocu-ai-jobs-api-openapi.yml
  format: yaml
  label: vidocu-ai Jobs API
  slug: vidocu-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-jobs-api-openapi.yml
- filename: vidocu-ai-knowledge-center-api-openapi.yml
  format: yaml
  label: vidocu-ai Knowledge Center API
  slug: vidocu-ai-knowledge-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-knowledge-center-api-openapi.yml
- filename: vidocu-ai-operations-api-openapi.yml
  format: yaml
  label: vidocu-ai Operations API
  slug: vidocu-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-operations-api-openapi.yml
- filename: vidocu-ai-projects-api-openapi.yml
  format: yaml
  label: vidocu-ai Projects API
  slug: vidocu-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-projects-api-openapi.yml
- filename: vidocu-ai-reference-api-openapi.yml
  format: yaml
  label: vidocu-ai Reference API
  slug: vidocu-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-reference-api-openapi.yml
- filename: vidocu-ai-remix-api-openapi.yml
  format: yaml
  label: vidocu-ai Remix API
  slug: vidocu-ai-remix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-remix-api-openapi.yml
- filename: vidocu-ai-studio-api-openapi.yml
  format: yaml
  label: vidocu-ai Studio API
  slug: vidocu-ai-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-studio-api-openapi.yml
- filename: vidocu-ai-tools-api-openapi.yml
  format: yaml
  label: vidocu-ai Tools API
  slug: vidocu-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-tools-api-openapi.yml
- filename: vidocu-ai-training-modules-api-openapi.yml
  format: yaml
  label: vidocu-ai Training Modules API
  slug: vidocu-ai-training-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-training-modules-api-openapi.yml
- filename: vidocu-ai-usage-api-openapi.yml
  format: yaml
  label: vidocu-ai Usage API
  slug: vidocu-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-usage-api-openapi.yml
- filename: vidocu-ai-videos-api-openapi.yml
  format: yaml
  label: vidocu-ai Videos API
  slug: vidocu-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-videos-api-openapi.yml
- filename: vidocu-ai-webhooks-api-openapi.yml
  format: yaml
  label: vidocu-ai Webhooks API
  slug: vidocu-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidocu-ai/openapi/vidocu-ai-webhooks-api-openapi.yml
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
  domain: vidocu.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 22:22:19 2027 GMT
  host: vidocu.ai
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
- cert_expires: May  7 23:59:59 2027 GMT
  host: api.vidocu.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: vidocu-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vidocu-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: vidocu-ai
provider_slug: vidocu-ai
slug: vidocu-ai-domain-security
source_filename: vidocu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidocu.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:22:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vidocu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vidocu.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidocu-ai/security/vidocu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Documentation
- SOP
- Training
- Knowledge Base
---
