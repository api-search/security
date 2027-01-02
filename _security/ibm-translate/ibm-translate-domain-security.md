---
api_specs:
- filename: ibm-translate-documents-api-openapi.yml
  format: yaml
  label: IBM Language Translator Documents API
  slug: ibm-translate-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-translate/openapi/ibm-translate-documents-api-openapi.yml
- filename: ibm-translate-languages-api-openapi.yml
  format: yaml
  label: IBM Language Translator Languages API
  slug: ibm-translate-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-translate/openapi/ibm-translate-languages-api-openapi.yml
- filename: ibm-translate-models-api-openapi.yml
  format: yaml
  label: IBM Language Translator Models API
  slug: ibm-translate-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-translate/openapi/ibm-translate-models-api-openapi.yml
- filename: ibm-translate-translation-api-openapi.yml
  format: yaml
  label: IBM Language Translator Translation API
  slug: ibm-translate-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-translate/openapi/ibm-translate-translation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ibm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - github
  - google
  - microsoft
hosts:
- cert_expires: Jun 27 23:59:59 2027 GMT
  host: www.ibm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: cloud.ibm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.us-south.language-translator.watson.cloud.ibm.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IBM Language Translator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IBM Language Translator, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IBM Language Translator
provider_slug: ibm-translate
slug: ibm-translate-domain-security
source_filename: ibm-translate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ibm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloud.ibm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: null\n- host: api.us-south.language-translator.watson.cloud.ibm.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ibm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - github\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/ibm-translate/security/ibm-translate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Translation
- Natural Language Processing
- Machine Translation
- IBM Watson
- Artificial Intelligence
- Text Analysis
- Deprecated
---
