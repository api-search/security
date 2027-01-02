---
api_specs:
- filename: shapes-models-api-openapi.yml
  format: yaml
  label: Shapes Models API
  slug: shapes-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapes/openapi/shapes-models-api-openapi.yml
- filename: shapes-shapes-api-openapi.yml
  format: yaml
  label: Shapes API
  slug: shapes-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapes/openapi/shapes-shapes-api-openapi.yml
- filename: shapes-chat-completions-api-openapi.yml
  format: yaml
  label: Shapes Chat Completions API
  slug: shapes-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapes/openapi/shapes-chat-completions-api-openapi.yml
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
  domain: shapes.inc
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 08:31:24 2027 GMT
  host: shapes.inc
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.shapes.inc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Shapes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shapes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shapes
provider_slug: shapes
slug: shapes-domain-security
source_filename: shapes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shapes.inc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:31:24 2027 GMT\n  hsts: false\n- host: api.shapes.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: shapes.inc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shapes/security/shapes-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Chat
- Social
- Conversational AI
- LLM
- Voice
- Developer API
---
