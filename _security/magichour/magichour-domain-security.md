---
api_specs:
- filename: magichour-audio-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Audio Projects API
  slug: magichour-audio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-audio-projects-api-openapi.yml
- filename: magichour-files-api-openapi.yml
  format: yaml
  label: Magic Hour Files API
  slug: magichour-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-files-api-openapi.yml
- filename: magichour-image-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Image Projects API
  slug: magichour-image-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-image-projects-api-openapi.yml
- filename: magichour-video-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Video Projects API
  slug: magichour-video-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-video-projects-api-openapi.yml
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
  domain: magichour.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - stripe
hosts:
- cert_expires: Jan 25 02:17:35 2027 GMT
  host: magichour.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 01:10:25 2027 GMT
  host: docs.magichour.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 25 02:17:35 2027 GMT
  host: api.magichour.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Magic Hour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magic Hour, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Magic Hour
provider_slug: magichour
slug: magichour-domain-security
source_filename: magichour-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magichour.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:17:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.magichour.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:10:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.magichour.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:17:35 2027 GMT\n  hsts: null\ndomains:\n- domain: magichour.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magichour/security/magichour-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Video
- Image Generation
- Audio
- Generative AI
- Voice Cloning
- Video Generation
- A2A
---
