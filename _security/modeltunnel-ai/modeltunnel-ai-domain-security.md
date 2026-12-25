---
api_specs:
- filename: modeltunnel-ai-openapi-generated.yml
  format: yaml
  label: ModelTunnel Chat Completions API
  slug: modeltunnel-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modeltunnel-ai/openapi/_ae-authored/modeltunnel-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modeltunnel.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 23:02:13 2027 GMT
  host: modeltunnel.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ModelTunnel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ModelTunnel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ModelTunnel
provider_slug: modeltunnel-ai
slug: modeltunnel-ai-domain-security
source_filename: modeltunnel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modeltunnel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:02:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: modeltunnel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modeltunnel-ai/security/modeltunnel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- AI Gateway
- Large Language Models
- Image Generation
- Video Generation
- Chat Completions
- OpenAI Compatible
---
