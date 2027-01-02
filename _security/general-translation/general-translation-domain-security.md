---
api_specs:
- filename: general-translation-context-api-openapi.yml
  format: yaml
  label: General Translation Context API
  slug: general-translation-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-context-api-openapi.yml
- filename: general-translation-files-api-openapi.yml
  format: yaml
  label: General Translation Files API
  slug: general-translation-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-files-api-openapi.yml
- filename: general-translation-project-api-openapi.yml
  format: yaml
  label: General Translation Project API
  slug: general-translation-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-project-api-openapi.yml
- filename: general-translation-translation-api-openapi.yml
  format: yaml
  label: General Translation API
  slug: general-translation-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-translation-api-openapi.yml
- filename: general-translation-context-management-api-openapi.yml
  format: yaml
  label: General Translation Context Management API
  slug: general-translation-context-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-context-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: generaltranslation.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gtx.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 15 14:30:56 2027 GMT
  host: generaltranslation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:11:21 2027 GMT
  host: api2.gtx.dev
  hsts: false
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
- cert_expires: Feb  9 09:36:29 2027 GMT
  host: api.gtx.dev
  hsts: false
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
name: General Translation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for General Translation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: General Translation
provider_slug: general-translation
slug: general-translation-domain-security
source_filename: general-translation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: generaltranslation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 14:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api2.gtx.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:11:21 2027 GMT\n  hsts: false\n- host: api.gtx.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:36:29 2027 GMT\n  hsts: false\ndomains:\n- domain: generaltranslation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gtx.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/general-translation/security/general-translation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Internationalization
- Localization
- Translation
- Developer Tools
- Artificial Intelligence
- i18n
- SDK
- Machine Translation
---
