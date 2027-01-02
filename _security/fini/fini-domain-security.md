---
api_specs:
- filename: fini-agents-api-openapi.yml
  format: yaml
  label: Fini Agents API
  slug: fini-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-agents-api-openapi.yml
- filename: fini-articles-api-openapi.yml
  format: yaml
  label: Fini Articles API
  slug: fini-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-articles-api-openapi.yml
- filename: fini-conversations-api-openapi.yml
  format: yaml
  label: Fini Conversations API
  slug: fini-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-conversations-api-openapi.yml
- filename: fini-knowledge-api-openapi.yml
  format: yaml
  label: Fini Knowledge API
  slug: fini-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-knowledge-api-openapi.yml
- filename: fini-knowledge-folders-api-openapi.yml
  format: yaml
  label: Fini Knowledge Folders API
  slug: fini-knowledge-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-knowledge-folders-api-openapi.yml
- filename: fini-prompts-api-openapi.yml
  format: yaml
  label: Fini Prompts API
  slug: fini-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-prompts-api-openapi.yml
- filename: fini-rules-api-openapi.yml
  format: yaml
  label: Fini Rules API
  slug: fini-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-rules-api-openapi.yml
- filename: fini-sources-api-openapi.yml
  format: yaml
  label: Fini Sources API
  slug: fini-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-sources-api-openapi.yml
- filename: fini-tags-api-openapi.yml
  format: yaml
  label: Fini Tags API
  slug: fini-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-tags-api-openapi.yml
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
  dnssec_validated: false
  domain: usefini.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 22 14:19:03 2027 GMT
  host: usefini.com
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
- cert_expires: Jan 23 16:36:20 2027 GMT
  host: docs.usefini.com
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
- cert_expires: Feb  9 19:29:03 2027 GMT
  host: api-prod.usefini.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fini Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fini, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fini
provider_slug: fini
slug: fini-domain-security
source_filename: fini-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usefini.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:19:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.usefini.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:36:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-prod.usefini.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:29:03 2027 GMT\n  hsts: null\ndomains:\n- domain: usefini.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 6\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fini/security/fini-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Service
- Customer Experience
- Knowledge Management
- Conversational AI
- Voice AI
- Help Desk
- Regulated Industries
---
