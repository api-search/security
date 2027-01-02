---
api_specs:
- filename: docspeed-ai-agents-api-openapi.yml
  format: yaml
  label: Docspeed Agents API
  slug: docspeed-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-agents-api-openapi.yml
- filename: docspeed-ai-chat-api-openapi.yml
  format: yaml
  label: Docspeed Chat API
  slug: docspeed-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-chat-api-openapi.yml
- filename: docspeed-ai-extraction-api-openapi.yml
  format: yaml
  label: Docspeed Extraction API
  slug: docspeed-ai-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-extraction-api-openapi.yml
- filename: docspeed-ai-files-api-openapi.yml
  format: yaml
  label: Docspeed Files API
  slug: docspeed-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-files-api-openapi.yml
- filename: docspeed-ai-generation-api-openapi.yml
  format: yaml
  label: Docspeed Generation API
  slug: docspeed-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-generation-api-openapi.yml
- filename: docspeed-ai-jobs-api-openapi.yml
  format: yaml
  label: Docspeed Jobs API
  slug: docspeed-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-jobs-api-openapi.yml
- filename: docspeed-ai-processing-api-openapi.yml
  format: yaml
  label: Docspeed Processing API
  slug: docspeed-ai-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docspeed-ai/openapi/docspeed-ai-processing-api-openapi.yml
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
  domain: docspeed.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 23:22:25 2027 GMT
  host: docspeed.ai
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
- cert_expires: Mar  7 23:22:25 2027 GMT
  host: api.docspeed.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Docspeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docspeed, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Docspeed
provider_slug: docspeed-ai
slug: docspeed-ai-domain-security
source_filename: docspeed-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docspeed.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:22:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docspeed.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:22:25 2027 GMT\n  hsts: null\ndomains:\n- domain: docspeed.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docspeed-ai/security/docspeed-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AP Invoice Extraction
- BPO
- Shared Services
- Document AI
- Financial Services
- Procurement Automation
---
