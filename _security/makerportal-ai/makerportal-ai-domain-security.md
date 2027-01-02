---
api_specs:
- filename: makerportal-ai-biquad-design-api-openapi.yml
  format: yaml
  label: MakerPortal Biquad Design API
  slug: makerportal-ai-biquad-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-biquad-design-api-openapi.yml
- filename: makerportal-ai-gaussian-beam-api-openapi.yml
  format: yaml
  label: MakerPortal Gaussian Beam API
  slug: makerportal-ai-gaussian-beam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-gaussian-beam-api-openapi.yml
- filename: makerportal-ai-llm-vram-fit-api-openapi.yml
  format: yaml
  label: MakerPortal Llm Vram Fit API
  slug: makerportal-ai-llm-vram-fit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-llm-vram-fit-api-openapi.yml
- filename: makerportal-ai-optics-resonator-api-openapi.yml
  format: yaml
  label: MakerPortal Optics Resonator API
  slug: makerportal-ai-optics-resonator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-optics-resonator-api-openapi.yml
- filename: makerportal-ai-port-length-api-openapi.yml
  format: yaml
  label: MakerPortal Port Length API
  slug: makerportal-ai-port-length-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-port-length-api-openapi.yml
- filename: makerportal-ai-room-modes-api-openapi.yml
  format: yaml
  label: MakerPortal Room Modes API
  slug: makerportal-ai-room-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-room-modes-api-openapi.yml
- filename: makerportal-ai-room-shape-band-api-openapi.yml
  format: yaml
  label: MakerPortal Room Shape Band API
  slug: makerportal-ai-room-shape-band-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-room-shape-band-api-openapi.yml
- filename: makerportal-ai-solenoid-field-api-openapi.yml
  format: yaml
  label: MakerPortal Solenoid Field API
  slug: makerportal-ai-solenoid-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-solenoid-field-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: makerportal.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 21:05:36 2027 GMT
  host: makerportal.ai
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
name: MakerPortal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MakerPortal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: MakerPortal
provider_slug: makerportal-ai
slug: makerportal-ai-domain-security
source_filename: makerportal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makerportal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: makerportal.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makerportal-ai/security/makerportal-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio Tools
- On-Device AI
- iOS Apps
---
