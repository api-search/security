---
api_specs:
- filename: tripo-ai-openapi-generated.yml
  format: yaml
  label: Tripo AI API
  slug: tripo-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripo-ai/openapi/_ae-authored/tripo-ai-openapi-generated.yml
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
  domain: tripo3d.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.tripo3d.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:40:27 2027 GMT
  host: platform.tripo3d.ai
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
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: api.tripo3d.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tripo AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tripo AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tripo AI
provider_slug: tripo-ai
slug: tripo-ai-domain-security
source_filename: tripo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tripo3d.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: false\n- host: platform.tripo3d.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:40:27 2027 GMT\n  hsts: false\n- host: api.tripo3d.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tripo3d.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/tripo-ai/security/tripo-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- 3D
- Generative AI
- 3D Modeling
- Text-to-3D
- Image-to-3D
- Rigging
- Animation
- Texturing
- Game Development
- Creative Tools
- Artificial Intelligence
- Generation
- Mesh
---
