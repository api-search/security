---
api_specs:
- filename: ressl-ai-providers-api-openapi.yml
  format: yaml
  label: Ressl Providers API
  slug: ressl-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ressl-ai/openapi/ressl-ai-providers-api-openapi.yml
- filename: ressl-ai-snapshots-api-openapi.yml
  format: yaml
  label: Ressl Snapshots API
  slug: ressl-ai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ressl-ai/openapi/ressl-ai-snapshots-api-openapi.yml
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
  domain: ressl.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 12:51:55 2027 GMT
  host: www.ressl.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:13:53 2027 GMT
  host: docs.ressl.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 21 08:18:43 2027 GMT
  host: simulation.ressl.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ressl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ressl, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ressl
provider_slug: ressl-ai
slug: ressl-ai-domain-security
source_filename: ressl-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ressl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:51:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ressl.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:13:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: simulation.ressl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:18:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ressl.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ressl-ai/security/ressl-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mock APIs
- API Testing
- AI Agents
- Agent Evaluation
- Sandbox
- Developer Tools
- Synthetic Data
- Software-as-a-Service
---
