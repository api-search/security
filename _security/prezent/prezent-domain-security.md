---
api_specs:
- filename: prezent-audiences-api-openapi.yml
  format: yaml
  label: Prezent Audiences API
  slug: prezent-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-audiences-api-openapi.yml
- filename: prezent-autogenerator-api-openapi.yml
  format: yaml
  label: Prezent AutoGenerator API
  slug: prezent-autogenerator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-autogenerator-api-openapi.yml
- filename: prezent-file-access-api-openapi.yml
  format: yaml
  label: Prezent File Access API
  slug: prezent-file-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-file-access-api-openapi.yml
- filename: prezent-health-api-openapi.yml
  format: yaml
  label: Prezent Health API
  slug: prezent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-health-api-openapi.yml
- filename: prezent-streaming-api-openapi.yml
  format: yaml
  label: Prezent Streaming API
  slug: prezent-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-streaming-api-openapi.yml
- filename: prezent-template-converter-api-openapi.yml
  format: yaml
  label: Prezent Template Converter API
  slug: prezent-template-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-template-converter-api-openapi.yml
- filename: prezent-themes-api-openapi.yml
  format: yaml
  label: Prezent Themes API
  slug: prezent-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-themes-api-openapi.yml
- filename: prezent-upload-api-openapi.yml
  format: yaml
  label: Prezent Upload API
  slug: prezent-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-upload-api-openapi.yml
- filename: prezent-webhooks-api-openapi.yml
  format: yaml
  label: Prezent Webhooks API
  slug: prezent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prezent/openapi/prezent-webhooks-api-openapi.yml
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
  domain: prezent.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - zoom
hosts:
- cert_expires: Feb  1 01:38:21 2027 GMT
  host: prezent.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: docs.prezent.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.prezent.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prezent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prezent, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Prezent
provider_slug: prezent
slug: prezent-domain-security
source_filename: prezent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prezent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:38:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.prezent.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prezent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: prezent.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prezent/security/prezent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Presentations
- Generative AI
- AI Agents
- Life Sciences
- Content Generation
- Enterprise
- MCP
- Productivity
---
