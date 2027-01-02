---
api_specs:
- filename: decagon-agent-versioning-api-openapi.yml
  format: yaml
  label: Decagon Agent Versioning API
  slug: decagon-agent-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-agent-versioning-api-openapi.yml
- filename: decagon-simulation-api-openapi.yml
  format: yaml
  label: Decagon Simulation API
  slug: decagon-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulation-api-openapi.yml
- filename: decagon-simulations-api-openapi.yml
  format: yaml
  label: Decagon Simulations API
  slug: decagon-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulations-api-openapi.yml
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
  domain: decagon.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 14 19:44:22 2027 GMT
  host: decagon.ai
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:09:43 2027 GMT
  host: api.decagon.ai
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
name: Decagon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decagon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Decagon
provider_slug: decagon
slug: decagon-domain-security
source_filename: decagon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decagon.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:44:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.decagon.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:09:43 2027 GMT\n  hsts: null\ndomains:\n- domain: decagon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decagon/security/decagon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agents
- Artificial Intelligence
- Chat
- Conversational AI
- Customer Experience
- Customer Service
- Enterprise
- Voice
---
