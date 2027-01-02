---
api_specs:
- filename: exactly-ai-images-v1-api-openapi.yml
  format: yaml
  label: Exactly Ai Images v1 API
  slug: exactly-ai-images-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly-ai/openapi/exactly-ai-images-v1-api-openapi.yml
- filename: exactly-ai-models-v1-api-openapi.yml
  format: yaml
  label: Exactly Ai Models v1 API
  slug: exactly-ai-models-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactly-ai/openapi/exactly-ai-models-v1-api-openapi.yml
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
  domain: exactly.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 17:11:25 2027 GMT
  host: www.exactly.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 21 16:58:30 2027 GMT
  host: api.exactly.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Exactly Ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exactly Ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Exactly Ai
provider_slug: exactly-ai
slug: exactly-ai-domain-security
source_filename: exactly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exactly.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:11:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.exactly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:58:30 2027 GMT\n  hsts: null\ndomains:\n- domain: exactly.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exactly-ai/security/exactly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Image Generation
- Generative AI
- Creative Tools
- Brands
- Machine Learning
- Media
---
