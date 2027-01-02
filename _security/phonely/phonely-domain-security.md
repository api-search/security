---
api_specs:
- filename: phonely-webhooks-asyncapi.yml
  format: yaml
  label: Phonely Webhooks API
  slug: phonely-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/phonely/asyncapi/phonely-webhooks-asyncapi.yml
- filename: phonely-agent-block-list-api-openapi.yml
  format: yaml
  label: Phonely Agent Block List API
  slug: phonely-agent-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-block-list-api-openapi.yml
- filename: phonely-agent-documents-api-openapi.yml
  format: yaml
  label: Phonely Agent Documents API
  slug: phonely-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-documents-api-openapi.yml
- filename: phonely-agent-generations-api-openapi.yml
  format: yaml
  label: Phonely Agent Generations API
  slug: phonely-agent-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-generations-api-openapi.yml
- filename: phonely-agent-websites-api-openapi.yml
  format: yaml
  label: Phonely Agent Websites API
  slug: phonely-agent-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-websites-api-openapi.yml
- filename: phonely-calls-api-openapi.yml
  format: yaml
  label: Phonely Calls API
  slug: phonely-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-calls-api-openapi.yml
- filename: phonely-duplicate-agent-api-openapi.yml
  format: yaml
  label: Phonely Duplicate Agent API
  slug: phonely-duplicate-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-duplicate-agent-api-openapi.yml
- filename: phonely-get-agent-api-openapi.yml
  format: yaml
  label: Phonely Get Agent API
  slug: phonely-get-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agent-api-openapi.yml
- filename: phonely-get-agents-api-openapi.yml
  format: yaml
  label: Phonely Get Agents API
  slug: phonely-get-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agents-api-openapi.yml
- filename: phonely-get-call-api-openapi.yml
  format: yaml
  label: Phonely Get Call API
  slug: phonely-get-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-call-api-openapi.yml
- filename: phonely-get-orgs-api-openapi.yml
  format: yaml
  label: Phonely Get Orgs API
  slug: phonely-get-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-orgs-api-openapi.yml
- filename: phonely-import-number-api-openapi.yml
  format: yaml
  label: Phonely Import Number API
  slug: phonely-import-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-import-number-api-openapi.yml
- filename: phonely-list-voices-api-openapi.yml
  format: yaml
  label: Phonely List Voices API
  slug: phonely-list-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-list-voices-api-openapi.yml
- filename: phonely-report-call-error-api-openapi.yml
  format: yaml
  label: Phonely Report Call Error API
  slug: phonely-report-call-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-report-call-error-api-openapi.yml
- filename: phonely-update-agent-api-openapi.yml
  format: yaml
  label: Phonely Update Agent API
  slug: phonely-update-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-update-agent-api-openapi.yml
- filename: phonely-agents-api-openapi.yml
  format: yaml
  label: Phonely Agents API
  slug: phonely-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agents-api-openapi.yml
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
  domain: phonely.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 01:39:16 2027 GMT
  host: www.phonely.ai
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
- cert_expires: Feb  8 18:02:37 2027 GMT
  host: docs.phonely.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  8 18:02:37 2027 GMT
  host: app.phonely.ai
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Phonely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phonely, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Phonely
provider_slug: phonely
slug: phonely-domain-security
source_filename: phonely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.phonely.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:39:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.phonely.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:02:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.phonely.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:02:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: phonely.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phonely/security/phonely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Voice AI
- Voice Agents
- Conversational AI
- Telephony
- Phone
- Call Center
- Contact Center
- SMS
- Webhook
- Workflow Automation
- Scheduling
- CRM
---
