---
api_specs:
- filename: languagetool-check-api-openapi.yml
  format: yaml
  label: LanguageTool Check API
  slug: languagetool-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/languagetool/openapi/languagetool-check-api-openapi.yml
- filename: languagetool-languages-api-openapi.yml
  format: yaml
  label: LanguageTool Languages API
  slug: languagetool-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/languagetool/openapi/languagetool-languages-api-openapi.yml
- filename: languagetool-words-api-openapi.yml
  format: yaml
  label: LanguageTool Words API
  slug: languagetool-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/languagetool/openapi/languagetool-words-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: languagetool.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: languagetoolplus.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:14:06 2027 GMT
  host: languagetool.org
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
- cert_expires: Feb 11 05:44:56 2027 GMT
  host: api.languagetool.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 05:46:14 2027 GMT
  host: api.languagetoolplus.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LanguageTool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LanguageTool, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LanguageTool
provider_slug: languagetool
slug: languagetool-domain-security
source_filename: languagetool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: languagetool.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:14:06 2027 GMT\n  hsts: false\n- host: api.languagetool.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:44:56 2027 GMT\n  hsts: null\n- host: api.languagetoolplus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:46:14 2027 GMT\n  hsts: null\ndomains:\n- domain: languagetool.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: languagetoolplus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/languagetool/security/languagetool-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Grammar
- Language
- Proofreading
- Spell Check
- Style Check
- Text Analysis
---
