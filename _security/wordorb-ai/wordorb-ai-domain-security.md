---
api_specs:
- filename: wordorb-ai-account-api-openapi.yml
  format: yaml
  label: Word Orb Account API
  slug: wordorb-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-account-api-openapi.yml
- filename: wordorb-ai-integrations-api-openapi.yml
  format: yaml
  label: Word Orb Integrations API
  slug: wordorb-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-integrations-api-openapi.yml
- filename: wordorb-ai-knowledge-graph-api-openapi.yml
  format: yaml
  label: Word Orb Knowledge Graph API
  slug: wordorb-ai-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-knowledge-graph-api-openapi.yml
- filename: wordorb-ai-lesson-orb-api-openapi.yml
  format: yaml
  label: Word Orb Lesson Orb API
  slug: wordorb-ai-lesson-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-lesson-orb-api-openapi.yml
- filename: wordorb-ai-quiz-orb-api-openapi.yml
  format: yaml
  label: Word Orb Quiz Orb API
  slug: wordorb-ai-quiz-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-quiz-orb-api-openapi.yml
- filename: wordorb-ai-search-api-openapi.yml
  format: yaml
  label: Word Orb Search API
  slug: wordorb-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-search-api-openapi.yml
- filename: wordorb-ai-system-api-openapi.yml
  format: yaml
  label: Word Orb System API
  slug: wordorb-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-system-api-openapi.yml
- filename: wordorb-ai-text-orb-api-openapi.yml
  format: yaml
  label: Word Orb Text Orb API
  slug: wordorb-ai-text-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-text-orb-api-openapi.yml
- filename: wordorb-ai-word-orb-api-openapi.yml
  format: yaml
  label: Word Orb Word Orb API
  slug: wordorb-ai-word-orb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordorb-ai/openapi/wordorb-ai-word-orb-api-openapi.yml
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
  domain: wordorb.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 20:17:34 2027 GMT
  host: wordorb.ai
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
- cert_expires: Feb 14 20:16:34 2027 GMT
  host: docs.wordorb.ai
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
- cert_expires: Feb 14 20:17:34 2027 GMT
  host: api.wordorb.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Word Orb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Word Orb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Word Orb
provider_slug: wordorb-ai
slug: wordorb-ai-domain-security
source_filename: wordorb-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordorb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:17:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.wordorb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:16:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wordorb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:17:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wordorb.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordorb-ai/security/wordorb-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vocabulary API
- Education
- Language Translation
- Knowledge Graph
- Lesson Content
- Assessment API
---
