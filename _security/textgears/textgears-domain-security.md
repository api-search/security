---
api_specs:
- filename: textgears-account-api-openapi.yml
  format: yaml
  label: TextGears Account API
  slug: textgears-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-account-api-openapi.yml
- filename: textgears-dictionaries-api-openapi.yml
  format: yaml
  label: TextGears Dictionaries API
  slug: textgears-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-dictionaries-api-openapi.yml
- filename: textgears-exceptions-api-openapi.yml
  format: yaml
  label: TextGears Exceptions API
  slug: textgears-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-exceptions-api-openapi.yml
- filename: textgears-grammar-api-openapi.yml
  format: yaml
  label: TextGears Grammar API
  slug: textgears-grammar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-grammar-api-openapi.yml
- filename: textgears-language-api-openapi.yml
  format: yaml
  label: TextGears Language API
  slug: textgears-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-language-api-openapi.yml
- filename: textgears-readability-api-openapi.yml
  format: yaml
  label: TextGears Readability API
  slug: textgears-readability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-readability-api-openapi.yml
- filename: textgears-summarization-api-openapi.yml
  format: yaml
  label: TextGears Summarization API
  slug: textgears-summarization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textgears/openapi/textgears-summarization-api-openapi.yml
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
  domain: textgears.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 29 18:12:33 2026 GMT
  host: textgears.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Dec 29 18:12:42 2026 GMT
  host: api.textgears.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 29 18:12:42 2026 GMT
  host: eu.api.textgears.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TextGears Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TextGears, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TextGears
provider_slug: textgears
slug: textgears-domain-security
source_filename: textgears-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: textgears.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 29 18:12:33 2026 GMT\n  hsts: false\n- host: api.textgears.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 18:12:42 2026 GMT\n  hsts: false\n- host: eu.api.textgears.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 18:12:42 2026 GMT\n  hsts: false\ndomains:\n- domain: textgears.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textgears/security/textgears-domain-security.yml
summary_line: TLSv1.2
tags:
- Grammar
- Spelling
- Text Analysis
- Readability
- Natural Language Processing
- Text Summarization
- Language Detection
---
