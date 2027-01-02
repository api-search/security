---
api_specs:
- filename: evolink-ai-openapi-generated.yml
  format: yaml
  label: EvoLink API
  slug: evolink-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolink-ai/openapi/_ae-authored/evolink-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: evolink.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 04:22:59 2027 GMT
  host: evolink.ai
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
- cert_expires: Feb 23 02:23:18 2027 GMT
  host: direct.evolink.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EvoLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EvoLink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EvoLink
provider_slug: evolink-ai
slug: evolink-ai-domain-security
source_filename: evolink-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evolink.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:22:59 2027 GMT\n  hsts: false\n- host: direct.evolink.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:23:18 2027 GMT\n  hsts: null\ndomains:\n- domain: evolink.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evolink-ai/security/evolink-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Model API
- Production AI
- Unified API
- Multi‑Model Access
- Video Generation
- Image Generation
- Audio Generation
- LLM
---
