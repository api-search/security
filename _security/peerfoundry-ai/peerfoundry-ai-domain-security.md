---
api_specs:
- filename: peerfoundry-ai-feedback-api-openapi.yml
  format: yaml
  label: PeerFoundry Feedback API
  slug: peerfoundry-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-feedback-api-openapi.yml
- filename: peerfoundry-ai-keys-api-openapi.yml
  format: yaml
  label: PeerFoundry Keys API
  slug: peerfoundry-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-keys-api-openapi.yml
- filename: peerfoundry-ai-run-api-openapi.yml
  format: yaml
  label: PeerFoundry Run API
  slug: peerfoundry-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-run-api-openapi.yml
- filename: peerfoundry-ai-to-markdown-api-openapi.yml
  format: yaml
  label: PeerFoundry To Markdown API
  slug: peerfoundry-ai-to-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-to-markdown-api-openapi.yml
- filename: peerfoundry-ai-transcribe-api-openapi.yml
  format: yaml
  label: PeerFoundry Transcribe API
  slug: peerfoundry-ai-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerfoundry-ai/openapi/peerfoundry-ai-transcribe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peerfoundry.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 08:42:25 2027 GMT
  host: peerfoundry.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PeerFoundry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeerFoundry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PeerFoundry
provider_slug: peerfoundry-ai
slug: peerfoundry-ai-domain-security
source_filename: peerfoundry-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peerfoundry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peerfoundry.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peerfoundry-ai/security/peerfoundry-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Code Execution
- Sandbox
- MCP
- Agent Coordination
- Idempotency
- Document Conversion
- Speech-to-Text
---
