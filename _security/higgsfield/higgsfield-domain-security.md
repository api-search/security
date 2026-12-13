---
api_specs:
- filename: higgsfield-kling-video-api-openapi.yml
  format: yaml
  label: Higgsfield Kling Video API
  slug: higgsfield-kling-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-kling-video-api-openapi.yml
- filename: higgsfield-minimax-api-openapi.yml
  format: yaml
  label: Higgsfield Minimax API
  slug: higgsfield-minimax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-minimax-api-openapi.yml
- filename: higgsfield-requests-api-openapi.yml
  format: yaml
  label: Higgsfield Requests API
  slug: higgsfield-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-requests-api-openapi.yml
- filename: higgsfield-soul-api-openapi.yml
  format: yaml
  label: Higgsfield Soul API
  slug: higgsfield-soul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-soul-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: higgsfield.ai
  spf: true
hosts:
- cert_expires: Mar  9 19:15:55 2027 GMT
  host: higgsfield.ai
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 09:51:06 2027 GMT
  host: docs.higgsfield.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 14:45:29 2027 GMT
  host: platform.higgsfield.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Higgsfield AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Higgsfield AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Higgsfield AI
provider_slug: higgsfield
slug: higgsfield-domain-security
source_filename: higgsfield-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: higgsfield.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.higgsfield.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:51:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.higgsfield.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:45:29 2027 GMT\n  hsts: null\ndomains:\n- domain: higgsfield.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/higgsfield/security/higgsfield-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- Machine Learning
- Media
- Content Creation
- Developer API
---
