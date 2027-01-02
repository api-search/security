---
api_specs:
- filename: avala-ai-agents-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Agents API
  slug: avala-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-agents-api-openapi.yml
- filename: avala-ai-exports-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Exports API
  slug: avala-ai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-exports-api-openapi.yml
- filename: avala-ai-fleet-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Fleet API
  slug: avala-ai-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-fleet-api-openapi.yml
- filename: avala-ai-inference-providers-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Inference Providers API
  slug: avala-ai-inference-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-inference-providers-api-openapi.yml
- filename: avala-ai-models-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Models API
  slug: avala-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-models-api-openapi.yml
- filename: avala-ai-organizations-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Organizations API
  slug: avala-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-organizations-api-openapi.yml
- filename: avala-ai-projects-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Projects API
  slug: avala-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-projects-api-openapi.yml
- filename: avala-ai-session-definitions-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Session Definitions API
  slug: avala-ai-session-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-session-definitions-api-openapi.yml
- filename: avala-ai-slices-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Slices API
  slug: avala-ai-slices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-slices-api-openapi.yml
- filename: avala-ai-storage-configs-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Storage Configs API
  slug: avala-ai-storage-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-storage-configs-api-openapi.yml
- filename: avala-ai-tasks-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Tasks API
  slug: avala-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-tasks-api-openapi.yml
- filename: avala-ai-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Webhook Deliveries API
  slug: avala-ai-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-webhook-deliveries-api-openapi.yml
- filename: avala-ai-webhooks-api-openapi.yml
  format: yaml
  label: Avala AI, Inc. Webhooks API
  slug: avala-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avala-ai/openapi/avala-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: avala.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  1 22:27:54 2027 GMT
  host: avala.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 01:46:29 2027 GMT
  host: api.avala.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Avala AI, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avala AI, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Avala AI, Inc.
provider_slug: avala-ai
slug: avala-ai-domain-security
source_filename: avala-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avala.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:27:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.avala.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:46:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: avala.ai\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avala-ai/security/avala-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Fleet Management
- Data
- Platform
- Machine Learning
---
