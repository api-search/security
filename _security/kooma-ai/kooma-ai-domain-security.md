---
api_specs:
- filename: kooma-ai-images-api-openapi.yml
  format: yaml
  label: Kooma Images API
  slug: kooma-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-images-api-openapi.yml
- filename: kooma-ai-mod-les-api-openapi.yml
  format: yaml
  label: Kooma Modèles API
  slug: kooma-ai-mod-les-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-mod-les-api-openapi.yml
- filename: kooma-ai-synth-se-vocale-api-openapi.yml
  format: yaml
  label: Kooma Synthèse vocale API
  slug: kooma-ai-synth-se-vocale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-synth-se-vocale-api-openapi.yml
- filename: kooma-ai-traduction-api-openapi.yml
  format: yaml
  label: Kooma Traduction API
  slug: kooma-ai-traduction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-traduction-api-openapi.yml
- filename: kooma-ai-transcription-api-openapi.yml
  format: yaml
  label: Kooma Transcription API
  slug: kooma-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-transcription-api-openapi.yml
- filename: kooma-ai-voix-api-openapi.yml
  format: yaml
  label: Kooma Voix API
  slug: kooma-ai-voix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kooma-ai/openapi/kooma-ai-voix-api-openapi.yml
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
  domain: kooma.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 20:31:35 2027 GMT
  host: kooma.ai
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
- cert_expires: Feb 25 20:31:35 2027 GMT
  host: developer.kooma.ai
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
- cert_expires: Feb 25 20:31:35 2027 GMT
  host: api.kooma.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kooma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kooma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kooma
provider_slug: kooma-ai
slug: kooma-ai-domain-security
source_filename: kooma-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kooma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:31:35 2027 GMT\n  hsts: null\n- host: developer.kooma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:31:35 2027 GMT\n  hsts: null\n- host: api.kooma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:31:35 2027 GMT\n  hsts: null\ndomains:\n- domain: kooma.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kooma-ai/security/kooma-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Voice
- Translation
- Bambara
- Intermo
- Company
---
