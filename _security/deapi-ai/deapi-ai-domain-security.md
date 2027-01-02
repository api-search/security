---
api_specs:
- filename: deapi-ai-client-api-api-openapi.yml
  format: yaml
  label: deapi-ai Client API
  slug: deapi-ai-client-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deapi-ai/openapi/deapi-ai-client-api-api-openapi.yml
- filename: deapi-ai-client-api-v2-api-openapi.yml
  format: yaml
  label: deapi-ai Client API v2 API
  slug: deapi-ai-client-api-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deapi-ai/openapi/deapi-ai-client-api-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deapi.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 23:00:04 2027 GMT
  host: deapi.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 09:15:43 2027 GMT
  host: docs.deapi.ai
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
- cert_expires: Mar  6 08:50:54 2027 GMT
  host: api.deapi.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: deapi-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for deapi-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: deapi-ai
provider_slug: deapi-ai
slug: deapi-ai-domain-security
source_filename: deapi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:00:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.deapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.deapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:50:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: deapi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deapi-ai/security/deapi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Generative AI
- Open Source
- Image Generation
- Text-to-Speech
- Video Transcription
---
