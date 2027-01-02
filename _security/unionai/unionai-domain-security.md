---
api_specs:
- filename: unionai-domains-api-openapi.yml
  format: yaml
  label: Union.ai Domains API
  slug: unionai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-domains-api-openapi.yml
- filename: unionai-executions-api-openapi.yml
  format: yaml
  label: Union.ai Executions API
  slug: unionai-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-executions-api-openapi.yml
- filename: unionai-launch-plans-api-openapi.yml
  format: yaml
  label: Union.ai Launch Plans API
  slug: unionai-launch-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-launch-plans-api-openapi.yml
- filename: unionai-node-executions-api-openapi.yml
  format: yaml
  label: Union.ai Node Executions API
  slug: unionai-node-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-node-executions-api-openapi.yml
- filename: unionai-projects-api-openapi.yml
  format: yaml
  label: Union.ai Projects API
  slug: unionai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-projects-api-openapi.yml
- filename: unionai-tasks-api-openapi.yml
  format: yaml
  label: Union.ai Tasks API
  slug: unionai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-tasks-api-openapi.yml
- filename: unionai-version-api-openapi.yml
  format: yaml
  label: Union.ai Version API
  slug: unionai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-version-api-openapi.yml
- filename: unionai-workflows-api-openapi.yml
  format: yaml
  label: Union.ai Workflows API
  slug: unionai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unionai/openapi/unionai-workflows-api-openapi.yml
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
  domain: union.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jan 29 07:21:21 2027 GMT
  host: www.union.ai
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
- host: <your-org>.app.union.ai
  https: false
  https_record:
    present: false
- host: serverless.union.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Union.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Union.ai, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Union.ai
provider_slug: unionai
slug: unionai-domain-security
source_filename: unionai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.union.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:21:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: <your-org>.app.union.ai\n  https_record:\n    present: false\n  https: false\n- host: serverless.union.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: union.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unionai/security/unionai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Orchestration
- Workflows
- MLOps
- Flyte
- Serverless
---
