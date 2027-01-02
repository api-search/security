---
api_specs:
- filename: systran-corpus-api-openapi.yml
  format: yaml
  label: SYSTRAN Corpus API
  slug: systran-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-corpus-api-openapi.yml
- filename: systran-dictionary-api-openapi.yml
  format: yaml
  label: SYSTRAN Dictionary API
  slug: systran-dictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-dictionary-api-openapi.yml
- filename: systran-file-translation-api-openapi.yml
  format: yaml
  label: SYSTRAN File Translation API
  slug: systran-file-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-file-translation-api-openapi.yml
- filename: systran-language-detection-api-openapi.yml
  format: yaml
  label: SYSTRAN Language Detection API
  slug: systran-language-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-language-detection-api-openapi.yml
- filename: systran-nlp-api-openapi.yml
  format: yaml
  label: SYSTRAN NLP API
  slug: systran-nlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-nlp-api-openapi.yml
- filename: systran-profiles-api-openapi.yml
  format: yaml
  label: SYSTRAN Profiles API
  slug: systran-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-profiles-api-openapi.yml
- filename: systran-supported-languages-api-openapi.yml
  format: yaml
  label: SYSTRAN Supported Languages API
  slug: systran-supported-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-supported-languages-api-openapi.yml
- filename: systran-translation-api-openapi.yml
  format: yaml
  label: SYSTRAN Translation API
  slug: systran-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systran/openapi/systran-translation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: systran.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 03:38:10 2027 GMT
  host: www.systran.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 03:38:10 2027 GMT
  host: docs.systran.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 04:44:16 2027 GMT
  host: api-translate.systran.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SYSTRAN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SYSTRAN, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SYSTRAN
provider_slug: systran
slug: systran-domain-security
source_filename: systran-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.systran.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:38:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.systran.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:38:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api-translate.systran.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:44:16 2027 GMT\n  hsts: null\ndomains:\n- domain: systran.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/systran/security/systran-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Machine Translation
- Translation
- Natural Language Processing
- Neural Machine Translation
- Localization
- Language Detection
---
