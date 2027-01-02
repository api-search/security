---
api_specs:
- filename: trigger-dev-batches-api-openapi.yml
  format: yaml
  label: Trigger.dev Batches API
  slug: trigger-dev-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-batches-api-openapi.yml
- filename: trigger-dev-deployments-api-openapi.yml
  format: yaml
  label: Trigger.dev Deployments API
  slug: trigger-dev-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-deployments-api-openapi.yml
- filename: trigger-dev-environment-variables-api-openapi.yml
  format: yaml
  label: Trigger.dev Environment Variables API
  slug: trigger-dev-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-environment-variables-api-openapi.yml
- filename: trigger-dev-query-api-openapi.yml
  format: yaml
  label: Trigger.dev Query API
  slug: trigger-dev-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-query-api-openapi.yml
- filename: trigger-dev-queues-api-openapi.yml
  format: yaml
  label: Trigger.dev Queues API
  slug: trigger-dev-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-queues-api-openapi.yml
- filename: trigger-dev-runs-api-openapi.yml
  format: yaml
  label: Trigger.dev Runs API
  slug: trigger-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-runs-api-openapi.yml
- filename: trigger-dev-schedules-api-openapi.yml
  format: yaml
  label: Trigger.dev Schedules API
  slug: trigger-dev-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-schedules-api-openapi.yml
- filename: trigger-dev-tasks-api-openapi.yml
  format: yaml
  label: Trigger.dev Tasks API
  slug: trigger-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-tasks-api-openapi.yml
- filename: trigger-dev-waitpoints-api-openapi.yml
  format: yaml
  label: Trigger.dev Waitpoints API
  slug: trigger-dev-waitpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-waitpoints-api-openapi.yml
- filename: trigger-dev-events-api-openapi.yml
  format: yaml
  label: Trigger.dev Events API
  slug: trigger-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trigger-dev/openapi/trigger-dev-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: trigger.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-self-hosted-instance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 03:51:27 2027 GMT
  host: trigger.dev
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
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.trigger.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-self-hosted-instance.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trigger.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trigger.dev, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Trigger.dev
provider_slug: trigger-dev
slug: trigger-dev-domain-security
source_filename: trigger-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trigger.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:51:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trigger.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\n- host: your-self-hosted-instance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: trigger.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-self-hosted-instance.com\n\
  \  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trigger-dev/security/trigger-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Workflow Automation
- Background Jobs
- Durable Execution
- TypeScript
- AI Agents
- Real-Time
- Open Source
---
