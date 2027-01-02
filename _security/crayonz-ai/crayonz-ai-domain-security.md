---
api_specs:
- filename: crayonz-ai-design-pipeline-api-openapi.yml
  format: yaml
  label: Crayonz Design Pipeline API
  slug: crayonz-ai-design-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-design-pipeline-api-openapi.yml
- filename: crayonz-ai-designs-api-openapi.yml
  format: yaml
  label: Crayonz Designs API
  slug: crayonz-ai-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-designs-api-openapi.yml
- filename: crayonz-ai-photoshoot-api-openapi.yml
  format: yaml
  label: Crayonz Photoshoot API
  slug: crayonz-ai-photoshoot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-photoshoot-api-openapi.yml
- filename: crayonz-ai-virtual-try-on-api-openapi.yml
  format: yaml
  label: Crayonz Virtual Try-On API
  slug: crayonz-ai-virtual-try-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crayonz-ai/openapi/crayonz-ai-virtual-try-on-api-openapi.yml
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
  domain: crayonz.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 04:11:58 2027 GMT
  host: crayonz.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  9 04:11:58 2027 GMT
  host: api.crayonz.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Crayonz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crayonz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crayonz
provider_slug: crayonz-ai
slug: crayonz-ai-domain-security
source_filename: crayonz-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crayonz.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:11:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.crayonz.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:11:58 2027 GMT\n  hsts: false\ndomains:\n- domain: crayonz.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crayonz-ai/security/crayonz-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Custom Apparel
- Print on Demand
- Merchandise
- AI Image Generation
- Design
- Marketplace
- E-Commerce
- India
---
