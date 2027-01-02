---
api_specs:
- filename: unulu-ai-claims-api-openapi.yml
  format: yaml
  label: unulu-ai Claims API
  slug: unulu-ai-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unulu-ai/openapi/unulu-ai-claims-api-openapi.yml
- filename: unulu-ai-feature-votes-api-openapi.yml
  format: yaml
  label: unulu-ai Feature Votes API
  slug: unulu-ai-feature-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unulu-ai/openapi/unulu-ai-feature-votes-api-openapi.yml
- filename: unulu-ai-sites-api-openapi.yml
  format: yaml
  label: unulu-ai Sites API
  slug: unulu-ai-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unulu-ai/openapi/unulu-ai-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unulu.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 26 05:08:43 2027 GMT
  host: unulu.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:35:26 2027 GMT
  host: api.unulu.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: unulu-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unulu-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: unulu-ai
provider_slug: unulu-ai
slug: unulu-ai-domain-security
source_filename: unulu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unulu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:08:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.unulu.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:35:26 2027 GMT\n  hsts: null\ndomains:\n- domain: unulu.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unulu-ai/security/unulu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Link-in-bio
- MCP
---
