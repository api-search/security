---
api_specs:
- filename: taskaid-ai-account-api-openapi.yml
  format: yaml
  label: Taskaid Account API
  slug: taskaid-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-account-api-openapi.yml
- filename: taskaid-ai-lists-api-openapi.yml
  format: yaml
  label: Taskaid Lists API
  slug: taskaid-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-lists-api-openapi.yml
- filename: taskaid-ai-plans-api-openapi.yml
  format: yaml
  label: Taskaid Plans API
  slug: taskaid-ai-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-plans-api-openapi.yml
- filename: taskaid-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskaid Tasks API
  slug: taskaid-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taskaid.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:27:28 2027 GMT
  host: taskaid.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taskaid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taskaid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Taskaid
provider_slug: taskaid-ai
slug: taskaid-ai-domain-security
source_filename: taskaid-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskaid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:27:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: taskaid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskaid-ai/security/taskaid-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Task Management
- Automation
- Productivity
---
