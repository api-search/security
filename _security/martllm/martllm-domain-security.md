---
api_specs:
- filename: martllm-openapi.yml
  format: yaml
  label: MartLLM API
  slug: martllm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/martllm/openapi/martllm-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: martllm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 26 11:26:00 2027 GMT
  host: martllm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 10:14:06 2027 GMT
  host: api.martllm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MartLLM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MartLLM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MartLLM
provider_slug: martllm
slug: martllm-domain-security
source_filename: martllm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: martllm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 11:26:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.martllm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: martllm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/martllm/security/martllm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Marketplace
- LLM
- Image Generation
- Video Generation
- Image-to-Video
- Music
- Speech
- Audio
- Video
- MCP
- Developers
- Creators
---
