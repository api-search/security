---
api_specs:
- filename: wordnik-account-api-openapi.yml
  format: yaml
  label: Wordnik Account API
  slug: wordnik-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnik/openapi/wordnik-account-api-openapi.yml
- filename: wordnik-word-api-openapi.yml
  format: yaml
  label: Wordnik Word API
  slug: wordnik-word-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnik/openapi/wordnik-word-api-openapi.yml
- filename: wordnik-word-list-api-openapi.yml
  format: yaml
  label: Wordnik Word List API
  slug: wordnik-word-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnik/openapi/wordnik-word-list-api-openapi.yml
- filename: wordnik-word-lists-api-openapi.yml
  format: yaml
  label: Wordnik Word Lists API
  slug: wordnik-word-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnik/openapi/wordnik-word-lists-api-openapi.yml
- filename: wordnik-words-api-openapi.yml
  format: yaml
  label: Wordnik Words API
  slug: wordnik-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordnik/openapi/wordnik-words-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wordnik.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: wordnik.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: developer.wordnik.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.wordnik.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wordnik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wordnik, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wordnik
provider_slug: wordnik
slug: wordnik-domain-security
source_filename: wordnik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordnik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developer.wordnik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.wordnik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wordnik.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/wordnik/security/wordnik-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Dictionaries
- Word Data
- English
- Lexicography
- Public APIs
---
