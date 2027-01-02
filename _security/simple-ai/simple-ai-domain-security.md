---
api_specs:
- filename: simple-ai-agents-api-openapi.yml
  format: yaml
  label: Simple AI Agents API
  slug: simple-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-agents-api-openapi.yml
- filename: simple-ai-call-notes-api-openapi.yml
  format: yaml
  label: Simple AI Call Notes API
  slug: simple-ai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-call-notes-api-openapi.yml
- filename: simple-ai-call-tags-api-openapi.yml
  format: yaml
  label: Simple AI Call Tags API
  slug: simple-ai-call-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-call-tags-api-openapi.yml
- filename: simple-ai-calls-api-openapi.yml
  format: yaml
  label: Simple AI Calls API
  slug: simple-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-calls-api-openapi.yml
- filename: simple-ai-contacts-api-openapi.yml
  format: yaml
  label: Simple AI Contacts API
  slug: simple-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-contacts-api-openapi.yml
- filename: simple-ai-custom-data-api-openapi.yml
  format: yaml
  label: Simple AI Custom Data API
  slug: simple-ai-custom-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-custom-data-api-openapi.yml
- filename: simple-ai-external-calls-api-openapi.yml
  format: yaml
  label: Simple AI External Calls API
  slug: simple-ai-external-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-external-calls-api-openapi.yml
- filename: simple-ai-feedback-api-openapi.yml
  format: yaml
  label: Simple AI Feedback API
  slug: simple-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-feedback-api-openapi.yml
- filename: simple-ai-interactions-api-openapi.yml
  format: yaml
  label: Simple AI Interactions API
  slug: simple-ai-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-interactions-api-openapi.yml
- filename: simple-ai-journeys-api-openapi.yml
  format: yaml
  label: Simple AI Journeys API
  slug: simple-ai-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-journeys-api-openapi.yml
- filename: simple-ai-numbers-api-openapi.yml
  format: yaml
  label: Simple AI Numbers API
  slug: simple-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-numbers-api-openapi.yml
- filename: simple-ai-voices-api-openapi.yml
  format: yaml
  label: Simple AI Voices API
  slug: simple-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-voices-api-openapi.yml
- filename: simple-ai-webhooks-api-openapi.yml
  format: yaml
  label: Simple AI Webhooks API
  slug: simple-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-webhooks-api-openapi.yml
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
  domain: usesimple.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 13 03:39:33 2027 GMT
  host: usesimple.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 14:42:38 2027 GMT
  host: docs.usesimple.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:23:27 2027 GMT
  host: api.usesimple.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Simple AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simple AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Simple AI
provider_slug: simple-ai
slug: simple-ai-domain-security
source_filename: simple-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usesimple.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:39:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.usesimple.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:42:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usesimple.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:23:27 2027 GMT\n  hsts: false\ndomains:\n- domain: usesimple.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simple-ai/security/simple-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Telephony
- Software-as-a-Service
- Automation
- Contact Center
---
