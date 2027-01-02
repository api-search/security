---
api_specs:
- filename: opusclip-brand-templates-api-openapi.yml
  format: yaml
  label: OpusClip Brand Templates API
  slug: opusclip-brand-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-brand-templates-api-openapi.yml
- filename: opusclip-censor-jobs-api-openapi.yml
  format: yaml
  label: OpusClip Censor Jobs API
  slug: opusclip-censor-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-censor-jobs-api-openapi.yml
- filename: opusclip-clip-project-api-openapi.yml
  format: yaml
  label: OpusClip Clip Project API
  slug: opusclip-clip-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-clip-project-api-openapi.yml
- filename: opusclip-collection-api-openapi.yml
  format: yaml
  label: OpusClip Collection API
  slug: opusclip-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-collection-api-openapi.yml
- filename: opusclip-collection-content-api-openapi.yml
  format: yaml
  label: OpusClip Collection Content API
  slug: opusclip-collection-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-collection-content-api-openapi.yml
- filename: opusclip-exportableclip-api-openapi.yml
  format: yaml
  label: OpusClip ExportableClip API
  slug: opusclip-exportableclip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-exportableclip-api-openapi.yml
- filename: opusclip-generative-jobs-api-openapi.yml
  format: yaml
  label: OpusClip Generative Jobs API
  slug: opusclip-generative-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-generative-jobs-api-openapi.yml
- filename: opusclip-social-posting-api-openapi.yml
  format: yaml
  label: OpusClip Social Posting API
  slug: opusclip-social-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-social-posting-api-openapi.yml
- filename: opusclip-transcripts-api-openapi.yml
  format: yaml
  label: OpusClip Transcripts API
  slug: opusclip-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-transcripts-api-openapi.yml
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
  domain: opus.pro
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  4 20:07:48 2027 GMT
  host: www.opus.pro
  hsts: false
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
- cert_expires: Mar 14 14:23:46 2027 GMT
  host: help.opus.pro
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 09:51:03 2027 GMT
  host: api.opus.pro
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpusClip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpusClip, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OpusClip
provider_slug: opusclip
slug: opusclip-domain-security
source_filename: opusclip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opus.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:07:48 2027 GMT\n  hsts: false\n- host: help.opus.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.opus.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:51:03 2027 GMT\n  hsts: null\ndomains:\n- domain: opus.pro\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n \
  \ mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opusclip/security/opusclip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Consumer
- Video
- Artificial Intelligence
- Video Editing
- Short-Form Video
- Social Media
- Content Creation
- MCP
- Developer API
---
