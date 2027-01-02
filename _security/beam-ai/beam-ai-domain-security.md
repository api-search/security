---
api_specs:
- filename: beam-ai-agent-context-files-api-openapi.yml
  format: yaml
  label: Beam AI Agent Context Files API
  slug: beam-ai-agent-context-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-context-files-api-openapi.yml
- filename: beam-ai-agent-graph-api-openapi.yml
  format: yaml
  label: Beam AI Agent Graph API
  slug: beam-ai-agent-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-graph-api-openapi.yml
- filename: beam-ai-agent-setup-api-openapi.yml
  format: yaml
  label: Beam AI Agent Setup API
  slug: beam-ai-agent-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-setup-api-openapi.yml
- filename: beam-ai-agent-skills-api-openapi.yml
  format: yaml
  label: Beam AI Agent Skills API
  slug: beam-ai-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-skills-api-openapi.yml
- filename: beam-ai-agent-task-api-openapi.yml
  format: yaml
  label: Beam AI Agent Task API
  slug: beam-ai-agent-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-task-api-openapi.yml
- filename: beam-ai-agent-views-api-openapi.yml
  format: yaml
  label: Beam AI Agent Views API
  slug: beam-ai-agent-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agent-views-api-openapi.yml
- filename: beam-ai-agents-api-openapi.yml
  format: yaml
  label: Beam AI Agents API
  slug: beam-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-agents-api-openapi.yml
- filename: beam-ai-complete-agent-graph-api-openapi.yml
  format: yaml
  label: Beam AI Complete Agent Graph API
  slug: beam-ai-complete-agent-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-complete-agent-graph-api-openapi.yml
- filename: beam-ai-custom-tool-api-openapi.yml
  format: yaml
  label: Beam AI Custom Tool API
  slug: beam-ai-custom-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-custom-tool-api-openapi.yml
- filename: beam-ai-tool-api-openapi.yml
  format: yaml
  label: Beam AI Tool API
  slug: beam-ai-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-tool-api-openapi.yml
- filename: beam-ai-user-api-openapi.yml
  format: yaml
  label: Beam AI User API
  slug: beam-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-ai/openapi/beam-ai-user-api-openapi.yml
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
  domain: beam.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beamstudio.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 02:21:37 2027 GMT
  host: beam.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 13:40:05 2027 GMT
  host: docs.beam.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 09:45:40 2027 GMT
  host: api.beamstudio.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Beam AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beam AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Beam AI
provider_slug: beam-ai
slug: beam-ai-domain-security
source_filename: beam-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:21:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.beam.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 13:40:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.beamstudio.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:45:40 2027 GMT\n  hsts: null\ndomains:\n- domain: beam.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ beamstudio.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beam-ai/security/beam-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Platform
---
