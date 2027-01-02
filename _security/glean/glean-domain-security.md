---
api_specs:
- filename: glean-activity-api-openapi.yml
  format: yaml
  label: Glean Activity API
  slug: glean-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-activity-api-openapi.yml
- filename: glean-agents-api-openapi.yml
  format: yaml
  label: Glean Agents API
  slug: glean-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-agents-api-openapi.yml
- filename: glean-announcements-api-openapi.yml
  format: yaml
  label: Glean Announcements API
  slug: glean-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-announcements-api-openapi.yml
- filename: glean-answers-api-openapi.yml
  format: yaml
  label: Glean Answers API
  slug: glean-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-answers-api-openapi.yml
- filename: glean-chat-api-openapi.yml
  format: yaml
  label: Glean Chat API
  slug: glean-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-chat-api-openapi.yml
- filename: glean-collections-api-openapi.yml
  format: yaml
  label: Glean Collections API
  slug: glean-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-collections-api-openapi.yml
- filename: glean-documents-api-openapi.yml
  format: yaml
  label: Glean Documents API
  slug: glean-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-documents-api-openapi.yml
- filename: glean-governance-api-openapi.yml
  format: yaml
  label: Glean Governance API
  slug: glean-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-governance-api-openapi.yml
- filename: glean-insights-api-openapi.yml
  format: yaml
  label: Glean Insights API
  slug: glean-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-insights-api-openapi.yml
- filename: glean-people-api-openapi.yml
  format: yaml
  label: Glean People API
  slug: glean-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-people-api-openapi.yml
- filename: glean-pins-api-openapi.yml
  format: yaml
  label: Glean Pins API
  slug: glean-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-pins-api-openapi.yml
- filename: glean-search-api-openapi.yml
  format: yaml
  label: Glean Search API
  slug: glean-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-search-api-openapi.yml
- filename: glean-shortcuts-api-openapi.yml
  format: yaml
  label: Glean Shortcuts API
  slug: glean-shortcuts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-shortcuts-api-openapi.yml
- filename: glean-summarize-api-openapi.yml
  format: yaml
  label: Glean Summarize API
  slug: glean-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-summarize-api-openapi.yml
- filename: glean-tools-api-openapi.yml
  format: yaml
  label: Glean Tools API
  slug: glean-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-tools-api-openapi.yml
- filename: glean-verification-api-openapi.yml
  format: yaml
  label: Glean Verification API
  slug: glean-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glean/openapi/glean-verification-api-openapi.yml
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
  domain: glean.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Mar  7 06:21:38 2027 GMT
  host: www.glean.com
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
- cert_expires: Mar  3 06:51:11 2027 GMT
  host: developers.glean.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Glean Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glean, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Glean
provider_slug: glean
slug: glean-domain-security
source_filename: glean-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.glean.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:21:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.glean.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:51:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: glean.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glean/security/glean-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agents
- Artificial Intelligence
- Answers
- Chat
- Connectors
- Enterprise Search
- Generative AI
- Indexing
- Knowledge
- RAG
- Search
- Work Assistant
- Knowledge Management
---
