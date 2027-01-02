---
api_specs:
- filename: speakeroo-app-filler-words-api-openapi.yml
  format: yaml
  label: Speakeroo Filler Words API
  slug: speakeroo-app-filler-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-filler-words-api-openapi.yml
- filename: speakeroo-app-me-api-openapi.yml
  format: yaml
  label: Speakeroo Me API
  slug: speakeroo-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-me-api-openapi.yml
- filename: speakeroo-app-pronunciations-api-openapi.yml
  format: yaml
  label: Speakeroo Pronunciations API
  slug: speakeroo-app-pronunciations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-pronunciations-api-openapi.yml
- filename: speakeroo-app-recordings-api-openapi.yml
  format: yaml
  label: Speakeroo Recordings API
  slug: speakeroo-app-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-recordings-api-openapi.yml
- filename: speakeroo-app-rubric-api-openapi.yml
  format: yaml
  label: Speakeroo Rubric API
  slug: speakeroo-app-rubric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-rubric-api-openapi.yml
- filename: speakeroo-app-sessions-api-openapi.yml
  format: yaml
  label: Speakeroo Sessions API
  slug: speakeroo-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-sessions-api-openapi.yml
- filename: speakeroo-app-topics-api-openapi.yml
  format: yaml
  label: Speakeroo Topics API
  slug: speakeroo-app-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-topics-api-openapi.yml
- filename: speakeroo-app-transcripts-api-openapi.yml
  format: yaml
  label: Speakeroo Transcripts API
  slug: speakeroo-app-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: speakeroo.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 01:35:55 2027 GMT
  host: speakeroo.app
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
- cert_expires: Feb  8 05:18:25 2027 GMT
  host: api.speakeroo.app
  hsts: null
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
name: Speakeroo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speakeroo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Speakeroo
provider_slug: speakeroo-app
slug: speakeroo-app-domain-security
source_filename: speakeroo-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speakeroo.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:35:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.speakeroo.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:18:25 2027 GMT\n  hsts: null\ndomains:\n- domain: speakeroo.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speakeroo-app/security/speakeroo-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Speaking Coach
- English Learning
- Free
- Web App
---
