---
api_specs:
- filename: vidu-ai-generation-api-openapi.yml
  format: yaml
  label: Vidu Generation API
  slug: vidu-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidu-ai/openapi/vidu-ai-generation-api-openapi.yml
- filename: vidu-ai-tasks-api-openapi.yml
  format: yaml
  label: Vidu Tasks API
  slug: vidu-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidu-ai/openapi/vidu-ai-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vidu.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 19:41:21 2027 GMT
  host: www.vidu.com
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
- cert_expires: Jan 25 19:41:21 2027 GMT
  host: platform.vidu.com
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
- cert_expires: Jan 25 19:41:21 2027 GMT
  host: api.vidu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vidu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vidu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vidu
provider_slug: vidu-ai
slug: vidu-ai-domain-security
source_filename: vidu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vidu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:41:21 2027 GMT\n  hsts: false\n- host: platform.vidu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:41:21 2027 GMT\n  hsts: false\n- host: api.vidu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:41:21 2027 GMT\n  hsts: null\ndomains:\n- domain: vidu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidu-ai/security/vidu-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Generation
- AI Video
- Generative AI
- Image-to-Video
- Reference-to-Video
- U-ViT
- Diffusion Models
---
