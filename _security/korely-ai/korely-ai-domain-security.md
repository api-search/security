---
api_specs:
- filename: korely-ai-account-api-openapi.yml
  format: yaml
  label: Korely Account API
  slug: korely-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-account-api-openapi.yml
- filename: korely-ai-admin-api-openapi.yml
  format: yaml
  label: Korely Admin API
  slug: korely-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-admin-api-openapi.yml
- filename: korely-ai-agents-api-openapi.yml
  format: yaml
  label: Korely Agents API
  slug: korely-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-agents-api-openapi.yml
- filename: korely-ai-audit-api-openapi.yml
  format: yaml
  label: Korely Audit API
  slug: korely-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-audit-api-openapi.yml
- filename: korely-ai-batch-api-openapi.yml
  format: yaml
  label: Korely Batch API
  slug: korely-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-batch-api-openapi.yml
- filename: korely-ai-context-api-openapi.yml
  format: yaml
  label: Korely Context API
  slug: korely-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-context-api-openapi.yml
- filename: korely-ai-events-api-openapi.yml
  format: yaml
  label: Korely Events API
  slug: korely-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-events-api-openapi.yml
- filename: korely-ai-facts-api-openapi.yml
  format: yaml
  label: Korely Facts API
  slug: korely-ai-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-facts-api-openapi.yml
- filename: korely-ai-hosted-api-openapi.yml
  format: yaml
  label: Korely Hosted API
  slug: korely-ai-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-hosted-api-openapi.yml
- filename: korely-ai-memories-api-openapi.yml
  format: yaml
  label: Korely Memories API
  slug: korely-ai-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-memories-api-openapi.yml
- filename: korely-ai-oauth-api-openapi.yml
  format: yaml
  label: Korely OAuth API
  slug: korely-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-oauth-api-openapi.yml
- filename: korely-ai-ops-api-openapi.yml
  format: yaml
  label: Korely Ops API
  slug: korely-ai-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-ops-api-openapi.yml
- filename: korely-ai-ping-api-openapi.yml
  format: yaml
  label: Korely Ping API
  slug: korely-ai-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-ping-api-openapi.yml
- filename: korely-ai-profile-api-openapi.yml
  format: yaml
  label: Korely Profile API
  slug: korely-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-profile-api-openapi.yml
- filename: korely-ai-users-api-openapi.yml
  format: yaml
  label: Korely Users API
  slug: korely-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korely-ai/openapi/korely-ai-users-api-openapi.yml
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
  domain: korely.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 20:23:10 2027 GMT
  host: korely.ai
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
- cert_expires: Feb  9 00:08:00 2027 GMT
  host: api.korely.ai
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
name: Korely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Korely, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Korely
provider_slug: korely-ai
slug: korely-ai-domain-security
source_filename: korely-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: korely.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:23:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.korely.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:08:00 2027 GMT\n  hsts: null\ndomains:\n- domain: korely.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/korely-ai/security/korely-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Bi-temporal
- Agents
---
