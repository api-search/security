---
api_specs:
- filename: amazon-transcribe-transcription-jobs-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcription Jobs API
  slug: amazon-transcribe-transcription-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-transcription-jobs-api-openapi.yml
- filename: amazon-transcribe-vocabularies-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Vocabularies API
  slug: amazon-transcribe-vocabularies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-vocabularies-api-openapi.yml
- filename: amazon-transcribe-call-analytics-category-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Call Analytics Category API
  slug: amazon-transcribe-call-analytics-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-call-analytics-category-api-openapi.yml
- filename: amazon-transcribe-call-analytics-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Call Analytics Job API
  slug: amazon-transcribe-call-analytics-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-call-analytics-job-api-openapi.yml
- filename: amazon-transcribe-language-model-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Language Model API
  slug: amazon-transcribe-language-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-language-model-api-openapi.yml
- filename: amazon-transcribe-medical-scribe-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Scribe Job API
  slug: amazon-transcribe-medical-scribe-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-scribe-job-api-openapi.yml
- filename: amazon-transcribe-medical-transcription-job-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Transcription Job API
  slug: amazon-transcribe-medical-transcription-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-transcription-job-api-openapi.yml
- filename: amazon-transcribe-medical-vocabulary-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Medical Vocabulary API
  slug: amazon-transcribe-medical-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-medical-vocabulary-api-openapi.yml
- filename: amazon-transcribe-operations-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Operations API
  slug: amazon-transcribe-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-operations-api-openapi.yml
- filename: amazon-transcribe-vocabulary-filter-api-openapi.yml
  format: yaml
  label: Amazon Transcribe Transcribe Vocabulary Filter API
  slug: amazon-transcribe-vocabulary-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-transcribe/openapi/amazon-transcribe-vocabulary-filter-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: transcribe.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Transcribe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Transcribe, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Transcribe
provider_slug: amazon-transcribe
slug: amazon-transcribe-domain-security
source_filename: amazon-transcribe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: transcribe.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-transcribe/security/amazon-transcribe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio Processing
- Amazon Web Services
- Machine Learning
- Speech Recognition
- Speech-to-Text
- Transcription
---
