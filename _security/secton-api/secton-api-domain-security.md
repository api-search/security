---
api_specs:
- filename: secton-api-models-api-openapi.yml
  format: yaml
  label: Secton API Models API
  slug: secton-api-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secton-api/openapi/secton-api-models-api-openapi.yml
- filename: secton-api-chat-completions-api-openapi.yml
  format: yaml
  label: Secton API Chat Completions API
  slug: secton-api-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secton-api/openapi/secton-api-chat-completions-api-openapi.yml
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
  dnssec_validated: false
  domain: secton.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 24 04:23:29 2027 GMT
  host: www.secton.org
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
- cert_expires: Feb 26 06:03:49 2027 GMT
  host: console.secton.org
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
- cert_expires: Feb 26 06:03:49 2027 GMT
  host: api.secton.org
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
name: Secton API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secton API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Secton API
provider_slug: secton-api
slug: secton-api-domain-security
source_filename: secton-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.secton.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:23:29 2027 GMT\n  hsts: null\n- host: console.secton.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:03:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.secton.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:03:49 2027 GMT\n  hsts: false\ndomains:\n- domain: secton.org\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secton-api/security/secton-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Inference
- LLM
- Chat Completions
- Generative AI
- Developer Tools
- OpenAI-Compatible
- Streaming
- Machine Learning
---
