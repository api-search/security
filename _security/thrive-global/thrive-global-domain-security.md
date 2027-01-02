---
api_specs:
- filename: thrive-global-audio-experiences-api-openapi.yml
  format: yaml
  label: Thrive Global audio experiences API
  slug: thrive-global-audio-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-audio-experiences-api-openapi.yml
- filename: thrive-global-auth-api-openapi.yml
  format: yaml
  label: Thrive Global Auth API
  slug: thrive-global-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-auth-api-openapi.yml
- filename: thrive-global-content-api-openapi.yml
  format: yaml
  label: Thrive Global Content API
  slug: thrive-global-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-content-api-openapi.yml
- filename: thrive-global-meditations-api-openapi.yml
  format: yaml
  label: Thrive Global Meditations API
  slug: thrive-global-meditations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-meditations-api-openapi.yml
- filename: thrive-global-programs-api-openapi.yml
  format: yaml
  label: Thrive Global Programs API
  slug: thrive-global-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-programs-api-openapi.yml
- filename: thrive-global-resets-api-openapi.yml
  format: yaml
  label: Thrive Global Resets API
  slug: thrive-global-resets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-resets-api-openapi.yml
- filename: thrive-global-search-api-openapi.yml
  format: yaml
  label: Thrive Global Search API
  slug: thrive-global-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-search-api-openapi.yml
- filename: thrive-global-stories-api-openapi.yml
  format: yaml
  label: Thrive Global Stories API
  slug: thrive-global-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrive-global/openapi/thrive-global-stories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thriveglobal.com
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
  - openai
hosts:
- cert_expires: Feb  8 00:53:53 2027 GMT
  host: www.thriveglobal.com
  hsts: false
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
- cert_expires: Mar  5 03:16:08 2027 GMT
  host: developers.thriveglobal.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 10 14:45:34 2027 GMT
  host: partners-api.thriveglobal.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Thrive Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thrive Global, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Thrive Global
provider_slug: thrive-global
slug: thrive-global-domain-security
source_filename: thrive-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thriveglobal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:53:53 2027 GMT\n  hsts: false\n- host: developers.thriveglobal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:16:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: partners-api.thriveglobal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:45:34 2027 GMT\n  hsts: null\ndomains:\n- domain: thriveglobal.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thrive-global/security/thrive-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Consumer
- Wellness
- Wellbeing
- Behavior Change
- Content
- Healthcare
- Employee Experience
---
