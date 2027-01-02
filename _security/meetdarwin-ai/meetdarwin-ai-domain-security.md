---
api_specs:
- filename: meetdarwin-ai-agent-api-openapi.yml
  format: yaml
  label: Darwin Agent API
  slug: meetdarwin-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-agent-api-openapi.yml
- filename: meetdarwin-ai-analytics-api-openapi.yml
  format: yaml
  label: Darwin Analytics API
  slug: meetdarwin-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-analytics-api-openapi.yml
- filename: meetdarwin-ai-chat-api-openapi.yml
  format: yaml
  label: Darwin Chat API
  slug: meetdarwin-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-chat-api-openapi.yml
- filename: meetdarwin-ai-contacts-api-openapi.yml
  format: yaml
  label: Darwin Contacts API
  slug: meetdarwin-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-contacts-api-openapi.yml
- filename: meetdarwin-ai-conversations-api-openapi.yml
  format: yaml
  label: Darwin Conversations API
  slug: meetdarwin-ai-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-conversations-api-openapi.yml
- filename: meetdarwin-ai-events-api-openapi.yml
  format: yaml
  label: Darwin Events API
  slug: meetdarwin-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-events-api-openapi.yml
- filename: meetdarwin-ai-experiments-api-openapi.yml
  format: yaml
  label: Darwin Experiments API
  slug: meetdarwin-ai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-experiments-api-openapi.yml
- filename: meetdarwin-ai-greetings-api-openapi.yml
  format: yaml
  label: Darwin Greetings API
  slug: meetdarwin-ai-greetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-greetings-api-openapi.yml
- filename: meetdarwin-ai-knowledge-api-openapi.yml
  format: yaml
  label: Darwin Knowledge API
  slug: meetdarwin-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-knowledge-api-openapi.yml
- filename: meetdarwin-ai-meetings-api-openapi.yml
  format: yaml
  label: Darwin Meetings API
  slug: meetdarwin-ai-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-meetings-api-openapi.yml
- filename: meetdarwin-ai-outcomes-api-openapi.yml
  format: yaml
  label: Darwin Outcomes API
  slug: meetdarwin-ai-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-outcomes-api-openapi.yml
- filename: meetdarwin-ai-personal-links-api-openapi.yml
  format: yaml
  label: Darwin Personal links API
  slug: meetdarwin-ai-personal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-personal-links-api-openapi.yml
- filename: meetdarwin-ai-privacy-api-openapi.yml
  format: yaml
  label: Darwin Privacy API
  slug: meetdarwin-ai-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-privacy-api-openapi.yml
- filename: meetdarwin-ai-webhooks-api-openapi.yml
  format: yaml
  label: Darwin Webhooks API
  slug: meetdarwin-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-webhooks-api-openapi.yml
- filename: meetdarwin-ai-workspace-api-openapi.yml
  format: yaml
  label: Darwin Workspace API
  slug: meetdarwin-ai-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meetdarwin-ai/openapi/meetdarwin-ai-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meetdarwin.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  6 14:33:49 2027 GMT
  host: meetdarwin.ai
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
- cert_expires: Feb  6 18:57:02 2027 GMT
  host: docs.meetdarwin.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 11 18:51:37 2027 GMT
  host: api.meetdarwin.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Darwin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Darwin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Darwin
provider_slug: meetdarwin-ai
slug: meetdarwin-ai-domain-security
source_filename: meetdarwin-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meetdarwin.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:33:49 2027 GMT\n  hsts: false\n- host: docs.meetdarwin.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:57:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.meetdarwin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 18:51:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: meetdarwin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meetdarwin-ai/security/meetdarwin-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Marketing
- Automation
- Conversational AI
---
