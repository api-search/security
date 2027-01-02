---
api_specs:
- filename: kourier-sh-feedback-api-openapi.yml
  format: yaml
  label: Kourier Feedback API
  slug: kourier-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kourier-sh/openapi/kourier-sh-feedback-api-openapi.yml
- filename: kourier-sh-chat-completions-api-openapi.yml
  format: yaml
  label: Kourier Chat Completions API
  slug: kourier-sh-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kourier-sh/openapi/kourier-sh-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kourier.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 06:45:00 2027 GMT
  host: kourier.sh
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
- cert_expires: Feb 12 06:52:36 2027 GMT
  host: docs.kourier.sh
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
- cert_expires: Feb 12 06:52:36 2027 GMT
  host: api.kourier.sh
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kourier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kourier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Kourier
provider_slug: kourier-sh
slug: kourier-sh-domain-security
source_filename: kourier-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kourier.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:45:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kourier.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:52:36 2027 GMT\n  hsts: false\n- host: api.kourier.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:52:36 2027 GMT\n  hsts: null\ndomains:\n- domain: kourier.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kourier-sh/security/kourier-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- Flat-rate
- Coding Agents
- Models
---
