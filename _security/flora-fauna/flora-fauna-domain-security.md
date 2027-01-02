---
api_specs:
- filename: flora-fauna-actions-api-openapi.yml
  format: yaml
  label: FLORA Actions API
  slug: flora-fauna-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-actions-api-openapi.yml
- filename: flora-fauna-assets-api-openapi.yml
  format: yaml
  label: FLORA Assets API
  slug: flora-fauna-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-assets-api-openapi.yml
- filename: flora-fauna-canvas-api-openapi.yml
  format: yaml
  label: FLORA Canvas API
  slug: flora-fauna-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-canvas-api-openapi.yml
- filename: flora-fauna-feedback-api-openapi.yml
  format: yaml
  label: FLORA Feedback API
  slug: flora-fauna-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-feedback-api-openapi.yml
- filename: flora-fauna-generations-api-openapi.yml
  format: yaml
  label: FLORA Generations API
  slug: flora-fauna-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-generations-api-openapi.yml
- filename: flora-fauna-models-api-openapi.yml
  format: yaml
  label: FLORA Models API
  slug: flora-fauna-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-models-api-openapi.yml
- filename: flora-fauna-projects-api-openapi.yml
  format: yaml
  label: FLORA Projects API
  slug: flora-fauna-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-projects-api-openapi.yml
- filename: flora-fauna-runs-api-openapi.yml
  format: yaml
  label: FLORA Runs API
  slug: flora-fauna-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-runs-api-openapi.yml
- filename: flora-fauna-technique-runs-api-openapi.yml
  format: yaml
  label: FLORA Technique Runs API
  slug: flora-fauna-technique-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-technique-runs-api-openapi.yml
- filename: flora-fauna-techniques-api-openapi.yml
  format: yaml
  label: FLORA Techniques API
  slug: flora-fauna-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-techniques-api-openapi.yml
- filename: flora-fauna-workspaces-api-openapi.yml
  format: yaml
  label: FLORA Workspaces API
  slug: flora-fauna-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flora-fauna/openapi/flora-fauna-workspaces-api-openapi.yml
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
  domain: florafauna.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flora.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 01:56:24 2027 GMT
  host: www.florafauna.ai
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
- cert_expires: Jan  6 16:27:57 2027 GMT
  host: developer.flora.ai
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
- cert_expires: Feb  9 17:13:45 2027 GMT
  host: agents.flora.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FLORA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLORA, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FLORA
provider_slug: flora-fauna
slug: flora-fauna-domain-security
source_filename: flora-fauna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.florafauna.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:56:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.flora.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 16:27:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agents.flora.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:13:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: florafauna.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: flora.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flora-fauna/security/flora-fauna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creative AI
- Generative AI
- Infinite Canvas
- Node-Based Workflows
- Creative Workspace
- Image Generation
- Video Generation
- AI Agents
- Multimodal AI
- Design Tools
- Creative Professionals
- FAUNA
- MCP
- Agent Tools
- Workflow Automation
---
