---
api_specs:
- filename: hourone-general-api-openapi.yml
  format: yaml
  label: Hourone General API
  slug: hourone-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-general-api-openapi.yml
- filename: hourone-keys-api-openapi.yml
  format: yaml
  label: Hourone Keys API
  slug: hourone-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-keys-api-openapi.yml
- filename: hourone-playground-api-openapi.yml
  format: yaml
  label: Hourone Playground API
  slug: hourone-playground-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-playground-api-openapi.yml
- filename: hourone-videos-api-openapi.yml
  format: yaml
  label: Hourone Videos API
  slug: hourone-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-videos-api-openapi.yml
- filename: hourone-voice-preview-api-openapi.yml
  format: yaml
  label: Hourone Voice Preview API
  slug: hourone-voice-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-voice-preview-api-openapi.yml
- filename: hourone-webhook-api-openapi.yml
  format: yaml
  label: Hourone Webhook API
  slug: hourone-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourone/openapi/hourone-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: hourone.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- host: hourone.ai
  https: false
  https_record:
    present: false
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: hourone.gitbook.io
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
- host: api.makereals.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hourone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hourone, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hourone
provider_slug: hourone
slug: hourone-domain-security
source_filename: hourone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hourone.ai\n  https_record:\n    present: false\n  https: false\n- host: hourone.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.makereals.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hourone.ai\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hourone/security/hourone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Video Generation
- Generative AI
- AI Avatars
- Text-to-Speech
- Media
- Content Creation
- Webhook
---
