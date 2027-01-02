---
api_specs:
- filename: yandex-translate-language-detection-api-openapi.yml
  format: yaml
  label: Yandex Translate API Language Detection API
  slug: yandex-translate-language-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yandex-translate/openapi/yandex-translate-language-detection-api-openapi.yml
- filename: yandex-translate-languages-api-openapi.yml
  format: yaml
  label: Yandex Translate API Languages API
  slug: yandex-translate-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yandex-translate/openapi/yandex-translate-languages-api-openapi.yml
- filename: yandex-translate-translation-api-openapi.yml
  format: yaml
  label: Yandex Translate API Translation API
  slug: yandex-translate-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yandex-translate/openapi/yandex-translate-translation-api-openapi.yml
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
  domain: yandex.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: yandex.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
hosts:
- cert_expires: May 11 20:59:59 2027 GMT
  host: yandex.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 20:59:59 2027 GMT
  host: translate.api.cloud.yandex.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Yandex Translate API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yandex Translate API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yandex Translate API
provider_slug: yandex-translate
slug: yandex-translate-domain-security
source_filename: yandex-translate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yandex.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 20:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: translate.api.cloud.yandex.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 20:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: yandex.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: yandex.net\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yandex-translate/security/yandex-translate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Machine Translation
- Natural Language Processing
- Language Detection
- Translation Dictionary
- Multilingual
- Yandex Cloud
- Localization
- Internationalization
---
