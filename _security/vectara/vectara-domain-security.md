---
api_specs:
- filename: vectara-agents-api-openapi.yml
  format: yaml
  label: Vectara Agents API
  slug: vectara-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-agents-api-openapi.yml
- filename: vectara-authentication-api-openapi.yml
  format: yaml
  label: Vectara Authentication API
  slug: vectara-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-authentication-api-openapi.yml
- filename: vectara-corpora-api-openapi.yml
  format: yaml
  label: Vectara Corpora API
  slug: vectara-corpora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-corpora-api-openapi.yml
- filename: vectara-documents-api-openapi.yml
  format: yaml
  label: Vectara Documents API
  slug: vectara-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-documents-api-openapi.yml
- filename: vectara-pipelines-api-openapi.yml
  format: yaml
  label: Vectara Pipelines API
  slug: vectara-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-pipelines-api-openapi.yml
- filename: vectara-query-api-openapi.yml
  format: yaml
  label: Vectara Query API
  slug: vectara-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-query-api-openapi.yml
- filename: vectara-tools-api-openapi.yml
  format: yaml
  label: Vectara Tools API
  slug: vectara-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectara/openapi/vectara-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vectara.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vectara.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Feb  7 23:06:47 2027 GMT
  host: www.vectara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:08:56 2027 GMT
  host: docs.vectara.com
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
- cert_expires: Feb 19 09:54:26 2027 GMT
  host: api.vectara.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vectara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectara, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vectara
provider_slug: vectara
slug: vectara-domain-security
source_filename: vectara-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vectara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:06:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vectara.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:08:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vectara.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:54:26 2027 GMT\n  hsts: null\ndomains:\n- domain: vectara.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vectara.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectara/security/vectara-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Corpora
- Embeddings
- Enterprise Search
- Generative AI
- Grounded Generation
- Hallucination Detection
- LLM
- MCP
- RAG
- Retrieval
- Search
- Semantic Search
- Vector Search
---
