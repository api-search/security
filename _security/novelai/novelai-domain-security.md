---
api_specs:
- filename: novelai-ai-api-openapi.yml
  format: yaml
  label: NovelAI /ai/ API
  slug: novelai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novelai/openapi/novelai-ai-api-openapi.yml
- filename: novelai-ai-module-api-openapi.yml
  format: yaml
  label: NovelAI /ai/module/ API
  slug: novelai-ai-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novelai/openapi/novelai-ai-module-api-openapi.yml
- filename: novelai-default-api-openapi.yml
  format: yaml
  label: NovelAI / API
  slug: novelai-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novelai/openapi/novelai-default-api-openapi.yml
- filename: novelai-user-api-openapi.yml
  format: yaml
  label: NovelAI /user/ API
  slug: novelai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novelai/openapi/novelai-user-api-openapi.yml
- filename: novelai-user-subscription-api-openapi.yml
  format: yaml
  label: NovelAI /user/subscription/ API
  slug: novelai-user-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novelai/openapi/novelai-user-subscription-api-openapi.yml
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
  domain: novelai.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 21:17:19 2027 GMT
  host: novelai.net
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
- cert_expires: Feb  6 22:45:03 2027 GMT
  host: api.novelai.net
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NovelAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NovelAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NovelAI
provider_slug: novelai
slug: novelai-domain-security
source_filename: novelai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: novelai.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:17:19 2027 GMT\n  hsts: false\n- host: api.novelai.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:45:03 2027 GMT\n  hsts: false\ndomains:\n- domain: novelai.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novelai/security/novelai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Image Generation
- LLM
- Storytelling
- AI Image Generation
- Story Generation
- Anime Art
- Creative Tools
---
