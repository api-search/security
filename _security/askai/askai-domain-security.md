---
api_specs:
- filename: askai-gptfy-api-api-openapi.yml
  format: yaml
  label: GPTfy GPTfy API
  slug: askai-gptfy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askai/openapi/askai-gptfy-api-api-openapi.yml
- filename: askai-chat-completions-api-openapi.yml
  format: yaml
  label: GPTfy Chat Completions API
  slug: askai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askai/openapi/askai-chat-completions-api-openapi.yml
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
  domain: askai.free
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 14:14:45 2027 GMT
  host: askai.free
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GPTfy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GPTfy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: GPTfy
provider_slug: askai
slug: askai-domain-security
source_filename: askai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askai.free\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:14:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: askai.free\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askai/security/askai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Language-Model
- Platform
---
