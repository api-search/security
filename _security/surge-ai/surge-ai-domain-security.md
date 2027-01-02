---
api_specs:
- filename: surge-ai-projects-api-openapi.yml
  format: yaml
  label: Surge AI Projects API
  slug: surge-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge-ai/openapi/surge-ai-projects-api-openapi.yml
- filename: surge-ai-tasks-api-openapi.yml
  format: yaml
  label: Surge AI Tasks API
  slug: surge-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge-ai/openapi/surge-ai-tasks-api-openapi.yml
- filename: surge-ai-teams-api-openapi.yml
  format: yaml
  label: Surge AI Teams API
  slug: surge-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge-ai/openapi/surge-ai-teams-api-openapi.yml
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
  domain: surgehq.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar  2 18:02:39 2027 GMT
  host: surgehq.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 20:18:10 2027 GMT
  host: www.surgehq.ai
  hsts: false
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
- cert_expires: Feb 27 00:54:34 2027 GMT
  host: app.surgehq.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Surge AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Surge AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Surge AI
provider_slug: surge-ai
slug: surge-ai-domain-security
source_filename: surge-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surgehq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:02:39 2027 GMT\n  hsts: false\n- host: www.surgehq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:18:10 2027 GMT\n  hsts: false\n- host: app.surgehq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 00:54:34 2027 GMT\n  hsts: false\ndomains:\n- domain: surgehq.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surge-ai/security/surge-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Human Data
- RLHF
- SFT
- Rubrics
- Verifiers
- RL Environments
- Multi-Modal
- Internationalization
- Labeling
---
