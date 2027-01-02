---
api_specs:
- filename: preuve-ai-agency-api-openapi.yml
  format: yaml
  label: Preuve AI Agency API
  slug: preuve-ai-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-agency-api-openapi.yml
- filename: preuve-ai-analyses-api-openapi.yml
  format: yaml
  label: Preuve AI Analyses API
  slug: preuve-ai-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-analyses-api-openapi.yml
- filename: preuve-ai-batches-api-openapi.yml
  format: yaml
  label: Preuve AI Batches API
  slug: preuve-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-batches-api-openapi.yml
- filename: preuve-ai-discovery-api-openapi.yml
  format: yaml
  label: Preuve AI Discovery API
  slug: preuve-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-discovery-api-openapi.yml
- filename: preuve-ai-tools-api-openapi.yml
  format: yaml
  label: Preuve AI Tools API
  slug: preuve-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-tools-api-openapi.yml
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
  domain: preuve.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 28 13:33:51 2027 GMT
  host: preuve.ai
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
- cert_expires: Feb  9 07:22:01 2027 GMT
  host: docs.preuve.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Preuve AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Preuve AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Preuve AI
provider_slug: preuve-ai
slug: preuve-ai-domain-security
source_filename: preuve-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: preuve.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.preuve.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:22:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: preuve.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preuve-ai/security/preuve-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Startups
- Validation
- Market Research
- Software-as-a-Service
---
