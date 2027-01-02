---
api_specs:
- filename: subcue-ai-discovery-api-openapi.yml
  format: yaml
  label: Subcue AI Discovery API
  slug: subcue-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcue-ai/openapi/subcue-ai-discovery-api-openapi.yml
- filename: subcue-ai-plans-api-openapi.yml
  format: yaml
  label: Subcue AI Plans API
  slug: subcue-ai-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcue-ai/openapi/subcue-ai-plans-api-openapi.yml
- filename: subcue-ai-releases-api-openapi.yml
  format: yaml
  label: Subcue AI Releases API
  slug: subcue-ai-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcue-ai/openapi/subcue-ai-releases-api-openapi.yml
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
  domain: subcue.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 14:33:00 2027 GMT
  host: subcue.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Subcue AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subcue AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Subcue AI
provider_slug: subcue-ai
slug: subcue-ai-domain-security
source_filename: subcue-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subcue.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:33:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: subcue.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subcue-ai/security/subcue-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Interview
- Assistant
- Real-Time
- Productivity
---
