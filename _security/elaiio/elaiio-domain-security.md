---
api_specs:
- filename: elaiio-account-api-tokens-api-openapi.yml
  format: yaml
  label: Elai.io Account & API tokens API
  slug: elaiio-account-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-account-api-tokens-api-openapi.yml
- filename: elaiio-avatars-api-openapi.yml
  format: yaml
  label: Elai.io Avatars API
  slug: elaiio-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-avatars-api-openapi.yml
- filename: elaiio-fonts-api-openapi.yml
  format: yaml
  label: Elai.io Fonts API
  slug: elaiio-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-fonts-api-openapi.yml
- filename: elaiio-llm-api-openapi.yml
  format: yaml
  label: Elai.io LLM API
  slug: elaiio-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-llm-api-openapi.yml
- filename: elaiio-outline-api-openapi.yml
  format: yaml
  label: Elai.io Outline API
  slug: elaiio-outline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-outline-api-openapi.yml
- filename: elaiio-quiz-api-openapi.yml
  format: yaml
  label: Elai.io Quiz API
  slug: elaiio-quiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-quiz-api-openapi.yml
- filename: elaiio-rendering-api-openapi.yml
  format: yaml
  label: Elai.io Rendering API
  slug: elaiio-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-rendering-api-openapi.yml
- filename: elaiio-story-api-openapi.yml
  format: yaml
  label: Elai.io Story API
  slug: elaiio-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-story-api-openapi.yml
- filename: elaiio-templates-api-openapi.yml
  format: yaml
  label: Elai.io Templates API
  slug: elaiio-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-templates-api-openapi.yml
- filename: elaiio-upload-folders-api-openapi.yml
  format: yaml
  label: Elai.io Upload folders API
  slug: elaiio-upload-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-upload-folders-api-openapi.yml
- filename: elaiio-uploads-api-openapi.yml
  format: yaml
  label: Elai.io Uploads API
  slug: elaiio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-uploads-api-openapi.yml
- filename: elaiio-users-api-openapi.yml
  format: yaml
  label: Elai.io Users API
  slug: elaiio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-users-api-openapi.yml
- filename: elaiio-videos-api-openapi.yml
  format: yaml
  label: Elai.io Videos API
  slug: elaiio-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-videos-api-openapi.yml
- filename: elaiio-voice-customizations-api-openapi.yml
  format: yaml
  label: Elai.io Voice customizations API
  slug: elaiio-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-voice-customizations-api-openapi.yml
- filename: elaiio-voices-api-openapi.yml
  format: yaml
  label: Elai.io Voices API
  slug: elaiio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-voices-api-openapi.yml
- filename: elaiio-webhooks-api-openapi.yml
  format: yaml
  label: Elai.io Webhooks API
  slug: elaiio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaiio/openapi/elaiio-webhooks-api-openapi.yml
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
  domain: elai.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 20 07:39:59 2027 GMT
  host: elai.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: elai.readme.io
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
- cert_expires: Feb 20 00:08:25 2027 GMT
  host: apis.elai.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Elai.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elai.io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elai.io
provider_slug: elaiio
slug: elaiio-domain-security
source_filename: elaiio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:39:59 2027 GMT\n  hsts: false\n- host: elai.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apis.elai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:08:25 2027 GMT\n  hsts: null\ndomains:\n- domain: elai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elaiio/security/elaiio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Automation
- Education
- Sales
---
