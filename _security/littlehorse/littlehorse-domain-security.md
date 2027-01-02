---
api_specs:
- filename: littlehorse-external-events-api-openapi.yml
  format: yaml
  label: LittleHorse External Events API
  slug: littlehorse-external-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-external-events-api-openapi.yml
- filename: littlehorse-node-runs-api-openapi.yml
  format: yaml
  label: LittleHorse Node Runs API
  slug: littlehorse-node-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-node-runs-api-openapi.yml
- filename: littlehorse-task-definitions-api-openapi.yml
  format: yaml
  label: LittleHorse Task Definitions API
  slug: littlehorse-task-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-task-definitions-api-openapi.yml
- filename: littlehorse-user-tasks-api-openapi.yml
  format: yaml
  label: LittleHorse User Tasks API
  slug: littlehorse-user-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-user-tasks-api-openapi.yml
- filename: littlehorse-workflow-runs-api-openapi.yml
  format: yaml
  label: LittleHorse Workflow Runs API
  slug: littlehorse-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-workflow-runs-api-openapi.yml
- filename: littlehorse-workflow-specs-api-openapi.yml
  format: yaml
  label: LittleHorse Workflow Specs API
  slug: littlehorse-workflow-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/littlehorse/openapi/littlehorse-workflow-specs-api-openapi.yml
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
  domain: littlehorse.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 06:08:40 2027 GMT
  host: littlehorse.dev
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
name: LittleHorse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LittleHorse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LittleHorse
provider_slug: littlehorse
slug: littlehorse-domain-security
source_filename: littlehorse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: littlehorse.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:08:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: littlehorse.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/littlehorse/security/littlehorse-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Microservices
---
