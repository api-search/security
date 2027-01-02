---
api_specs:
- filename: taskfuel-ai-account-api-openapi.yml
  format: yaml
  label: TaskFuel Account API
  slug: taskfuel-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-account-api-openapi.yml
- filename: taskfuel-ai-calls-api-openapi.yml
  format: yaml
  label: TaskFuel Calls API
  slug: taskfuel-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-calls-api-openapi.yml
- filename: taskfuel-ai-connection-api-openapi.yml
  format: yaml
  label: TaskFuel Connection API
  slug: taskfuel-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-connection-api-openapi.yml
- filename: taskfuel-ai-discovery-api-openapi.yml
  format: yaml
  label: TaskFuel Discovery API
  slug: taskfuel-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-discovery-api-openapi.yml
- filename: taskfuel-ai-feedback-api-openapi.yml
  format: yaml
  label: TaskFuel Feedback API
  slug: taskfuel-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-feedback-api-openapi.yml
- filename: taskfuel-ai-operations-api-openapi.yml
  format: yaml
  label: TaskFuel Operations API
  slug: taskfuel-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-operations-api-openapi.yml
- filename: taskfuel-ai-setup-api-openapi.yml
  format: yaml
  label: TaskFuel Setup API
  slug: taskfuel-ai-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskfuel-ai/openapi/taskfuel-ai-setup-api-openapi.yml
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
  domain: taskfuel.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 20:17:01 2027 GMT
  host: taskfuel.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 14 12:33:59 2027 GMT
  host: app.taskfuel.ai
  hsts: false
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
name: TaskFuel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskFuel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TaskFuel
provider_slug: taskfuel-ai
slug: taskfuel-ai-domain-security
source_filename: taskfuel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskfuel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:17:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.taskfuel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:33:59 2027 GMT\n  hsts: false\ndomains:\n- domain: taskfuel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskfuel-ai/security/taskfuel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Payments
- Tools
- Integration
- Platform
- Company
---
