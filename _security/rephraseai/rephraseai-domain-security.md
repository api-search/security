---
api_specs:
- filename: rephraseai-actor-api-openapi.yml
  format: yaml
  label: Rephrase.ai Actor API
  slug: rephraseai-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephraseai/openapi/rephraseai-actor-api-openapi.yml
- filename: rephraseai-authentication-api-openapi.yml
  format: yaml
  label: Rephrase.ai Authentication API
  slug: rephraseai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephraseai/openapi/rephraseai-authentication-api-openapi.yml
- filename: rephraseai-video-api-openapi.yml
  format: yaml
  label: Rephrase.ai Video API
  slug: rephraseai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephraseai/openapi/rephraseai-video-api-openapi.yml
- filename: rephraseai-voice-api-openapi.yml
  format: yaml
  label: Rephrase.ai Voice API
  slug: rephraseai-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephraseai/openapi/rephraseai-voice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rephrase.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Mar 16 01:37:31 2027 GMT
  host: rephrase.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: studio-rephrase-api.readme.io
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
- cert_expires: Mar 16 09:42:31 2027 GMT
  host: auth.rephrase.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rephrase.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rephrase.ai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rephrase.ai
provider_slug: rephraseai
slug: rephraseai-domain-security
source_filename: rephraseai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rephrase.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 01:37:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: studio-rephrase-api.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: auth.rephrase.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:42:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rephrase.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n \
  \ mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rephraseai/security/rephraseai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video
- Video Generation
- Avatars
- Media
- Content Creation
---
