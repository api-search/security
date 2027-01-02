---
api_specs:
- filename: synthesia-assets-api-openapi.yml
  format: yaml
  label: Synthesia Assets API
  slug: synthesia-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-assets-api-openapi.yml
- filename: synthesia-dubbing-api-openapi.yml
  format: yaml
  label: Synthesia Dubbing API
  slug: synthesia-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-dubbing-api-openapi.yml
- filename: synthesia-templates-api-openapi.yml
  format: yaml
  label: Synthesia Templates API
  slug: synthesia-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-templates-api-openapi.yml
- filename: synthesia-translations-api-openapi.yml
  format: yaml
  label: Synthesia Translations API
  slug: synthesia-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-translations-api-openapi.yml
- filename: synthesia-videos-api-openapi.yml
  format: yaml
  label: Synthesia Videos API
  slug: synthesia-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-videos-api-openapi.yml
- filename: synthesia-webhooks-api-openapi.yml
  format: yaml
  label: Synthesia Webhooks API
  slug: synthesia-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-webhooks-api-openapi.yml
- filename: synthesia-audit-logs-api-openapi.yml
  format: yaml
  label: Synthesia Audit Logs API
  slug: synthesia-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthesia/openapi/synthesia-audit-logs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: synthesia.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Feb  9 23:37:27 2027 GMT
  host: www.synthesia.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 08:52:22 2027 GMT
  host: docs.synthesia.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.synthesia.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Synthesia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synthesia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Synthesia
provider_slug: synthesia
slug: synthesia-domain-security
source_filename: synthesia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synthesia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.synthesia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:52:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.synthesia.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: synthesia.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synthesia/security/synthesia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Generative AI
- Video
- Avatars
- Video Generation
- Voice
- Dubbing
- Translation
- Templates
- Enterprise
- Learning
---
