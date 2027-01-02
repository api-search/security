---
api_specs:
- filename: deepl-voice-api-openapi.yml
  format: yaml
  label: DeepL Voice API
  slug: deepl-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voice-api-openapi.yml
- filename: deepl-adminapi-api-openapi.yml
  format: yaml
  label: DeepL Admin API
  slug: deepl-adminapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-adminapi-api-openapi.yml
- filename: deepl-correcttext-api-openapi.yml
  format: yaml
  label: DeepL Correct Text API
  slug: deepl-correcttext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-correcttext-api-openapi.yml
- filename: deepl-manageglossaries-api-openapi.yml
  format: yaml
  label: DeepL Manage Glossaries API
  slug: deepl-manageglossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-manageglossaries-api-openapi.yml
- filename: deepl-managemultilingualglossaries-api-openapi.yml
  format: yaml
  label: DeepL Manage Multilingual Glossaries API
  slug: deepl-managemultilingualglossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managemultilingualglossaries-api-openapi.yml
- filename: deepl-managespokenterms-api-openapi.yml
  format: yaml
  label: DeepL Manage Spoken Terms API
  slug: deepl-managespokenterms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managespokenterms-api-openapi.yml
- filename: deepl-metainformation-api-openapi.yml
  format: yaml
  label: DeepL Meta Information API
  slug: deepl-metainformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-metainformation-api-openapi.yml
- filename: deepl-qualityevaluation-api-openapi.yml
  format: yaml
  label: DeepL Quality Evaluation API
  slug: deepl-qualityevaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-qualityevaluation-api-openapi.yml
- filename: deepl-rephrasetext-api-openapi.yml
  format: yaml
  label: DeepL Rephrase Text API
  slug: deepl-rephrasetext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-rephrasetext-api-openapi.yml
- filename: deepl-style-rules-api-openapi.yml
  format: yaml
  label: DeepL Style Rules API
  slug: deepl-style-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-style-rules-api-openapi.yml
- filename: deepl-translatedocuments-api-openapi.yml
  format: yaml
  label: DeepL Translate Documents API
  slug: deepl-translatedocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translatedocuments-api-openapi.yml
- filename: deepl-translatetext-api-openapi.yml
  format: yaml
  label: DeepL Translate Text API
  slug: deepl-translatetext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translatetext-api-openapi.yml
- filename: deepl-translationmemories-api-openapi.yml
  format: yaml
  label: DeepL Translation Memories API
  slug: deepl-translationmemories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translationmemories-api-openapi.yml
- filename: deepl-voiceapi-api-openapi.yml
  format: yaml
  label: DeepL Voice API
  slug: deepl-voiceapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voiceapi-api-openapi.yml
- filename: deepl-voicetranslatejob-api-openapi.yml
  format: yaml
  label: DeepL Voice Translate Job API
  slug: deepl-voicetranslatejob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voicetranslatejob-api-openapi.yml
- filename: deepl-managestyleprofiles-api-openapi.yml
  format: yaml
  label: DeepL Manage Style Profiles API
  slug: deepl-managestyleprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managestyleprofiles-api-openapi.yml
- filename: deepl-exampledocuments-api-openapi.yml
  format: yaml
  label: DeepL Example Documents API
  slug: deepl-exampledocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-exampledocuments-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deepl.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Feb 17 16:46:39 2027 GMT
  host: www.deepl.com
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
- cert_expires: Feb  1 22:35:00 2027 GMT
  host: developers.deepl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 19:15:21 2027 GMT
  host: api.deepl.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DeepL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepL, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DeepL
provider_slug: deepl
slug: deepl-domain-security
source_filename: deepl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deepl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:46:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.deepl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:35:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.deepl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:15:21 2027 GMT\n  hsts: null\ndomains:\n- domain: deepl.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0\
  \ issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepl/security/deepl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Deep Learning
- Glossary
- Localization
- Machine Learning
- Machine Translation
- Translation
- Real-Time
---
