---
api_specs:
- filename: sprite-ai-cancel-api-openapi.yml
  format: yaml
  label: Sprite AI Cancel API
  slug: sprite-ai-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-cancel-api-openapi.yml
- filename: sprite-ai-palettes-api-openapi.yml
  format: yaml
  label: Sprite AI Palettes API
  slug: sprite-ai-palettes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-palettes-api-openapi.yml
- filename: sprite-ai-sprite-ai-api-api-openapi.yml
  format: yaml
  label: Sprite AI Sprite AI API
  slug: sprite-ai-sprite-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-sprite-ai-api-api-openapi.yml
- filename: sprite-ai-sprites-api-openapi.yml
  format: yaml
  label: Sprite AI Sprites API
  slug: sprite-ai-sprites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-sprites-api-openapi.yml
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
  domain: sprite-ai.art
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 20:00:48 2027 GMT
  host: www.sprite-ai.art
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sprite AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sprite AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sprite AI
provider_slug: sprite-ai
slug: sprite-ai-domain-security
source_filename: sprite-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sprite-ai.art\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 20:00:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sprite-ai.art\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sprite-ai/security/sprite-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Gaming
- Graphics
- REST API
---
