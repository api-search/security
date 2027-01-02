---
api_specs:
- filename: luma-labs-credits-api-openapi.yml
  format: yaml
  label: Luma AI Credits API
  slug: luma-labs-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma-labs/openapi/luma-labs-credits-api-openapi.yml
- filename: luma-labs-generations-api-openapi.yml
  format: yaml
  label: Luma AI Generations API
  slug: luma-labs-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma-labs/openapi/luma-labs-generations-api-openapi.yml
- filename: luma-labs-ping-api-openapi.yml
  format: yaml
  label: Luma AI Ping API
  slug: luma-labs-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma-labs/openapi/luma-labs-ping-api-openapi.yml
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
  domain: lumalabs.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Jan 21 10:48:22 2027 GMT
  host: lumalabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 11:53:41 2027 GMT
  host: docs.lumalabs.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan  7 23:59:59 2027 GMT
  host: api.lumalabs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Luma AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luma AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Luma AI
provider_slug: luma-labs
slug: luma-labs-domain-security
source_filename: luma-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:48:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lumalabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:53:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lumalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lumalabs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luma-labs/security/luma-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Generative AI
- Video
- Image
- Video Generation
- Image-to-Video
- Upscaling
- Reframing
- Dream Machine
- Ray
- Photon
- Creative Tools
---
