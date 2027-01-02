---
api_specs:
- filename: coval-ai-agents-api-openapi.yml
  format: yaml
  label: Coval Agents API
  slug: coval-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-agents-api-openapi.yml
- filename: coval-ai-conversations-api-openapi.yml
  format: yaml
  label: Coval Conversations API
  slug: coval-ai-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-conversations-api-openapi.yml
- filename: coval-ai-metrics-api-openapi.yml
  format: yaml
  label: Coval Metrics API
  slug: coval-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-metrics-api-openapi.yml
- filename: coval-ai-mutations-api-openapi.yml
  format: yaml
  label: Coval Mutations API
  slug: coval-ai-mutations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-mutations-api-openapi.yml
- filename: coval-ai-personas-api-openapi.yml
  format: yaml
  label: Coval Personas API
  slug: coval-ai-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-personas-api-openapi.yml
- filename: coval-ai-reports-api-openapi.yml
  format: yaml
  label: Coval Reports API
  slug: coval-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-reports-api-openapi.yml
- filename: coval-ai-run-templates-api-openapi.yml
  format: yaml
  label: Coval Run Templates API
  slug: coval-ai-run-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-run-templates-api-openapi.yml
- filename: coval-ai-runs-api-openapi.yml
  format: yaml
  label: Coval Runs API
  slug: coval-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-runs-api-openapi.yml
- filename: coval-ai-scheduled-runs-api-openapi.yml
  format: yaml
  label: Coval Scheduled Runs API
  slug: coval-ai-scheduled-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-scheduled-runs-api-openapi.yml
- filename: coval-ai-simulations-api-openapi.yml
  format: yaml
  label: Coval Simulations API
  slug: coval-ai-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-simulations-api-openapi.yml
- filename: coval-ai-test-cases-api-openapi.yml
  format: yaml
  label: Coval Test Cases API
  slug: coval-ai-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-test-cases-api-openapi.yml
- filename: coval-ai-test-sets-api-openapi.yml
  format: yaml
  label: Coval Test Sets API
  slug: coval-ai-test-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coval-ai/openapi/coval-ai-test-sets-api-openapi.yml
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
  domain: coval.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 16:27:15 2027 GMT
  host: www.coval.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 01:16:56 2027 GMT
  host: docs.coval.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.coval.dev
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coval Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coval, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coval
provider_slug: coval-ai
slug: coval-ai-domain-security
source_filename: coval-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coval.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 16:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.coval.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 01:16:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.coval.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coval.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coval-ai/security/coval-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Voice AI
- Simulation
- Evaluation
- Testing
---
