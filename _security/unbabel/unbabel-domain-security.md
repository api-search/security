---
api_specs:
- filename: unbabel-account-api-openapi.yml
  format: yaml
  label: Unbabel Account API
  slug: unbabel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-account-api-openapi.yml
- filename: unbabel-language-pairs-api-openapi.yml
  format: yaml
  label: Unbabel Language Pairs API
  slug: unbabel-language-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-language-pairs-api-openapi.yml
- filename: unbabel-machine-translation-api-openapi.yml
  format: yaml
  label: Unbabel Machine Translation API
  slug: unbabel-machine-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-machine-translation-api-openapi.yml
- filename: unbabel-tone-and-topic-api-openapi.yml
  format: yaml
  label: Unbabel Tone and Topic API
  slug: unbabel-tone-and-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-tone-and-topic-api-openapi.yml
- filename: unbabel-translation-api-openapi.yml
  format: yaml
  label: Unbabel Translation API
  slug: unbabel-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-translation-api-openapi.yml
- filename: unbabel-word-count-api-openapi.yml
  format: yaml
  label: Unbabel Word Count API
  slug: unbabel-word-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbabel/openapi/unbabel-word-count-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unbabel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Feb 17 21:22:55 2027 GMT
  host: unbabel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 18:34:57 2027 GMT
  host: developers.unbabel.com
  hsts: null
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
- cert_expires: Feb 17 21:22:55 2027 GMT
  host: api.unbabel.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unbabel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unbabel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Unbabel
provider_slug: unbabel
slug: unbabel-domain-security
source_filename: unbabel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unbabel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:22:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.unbabel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:34:57 2027 GMT\n  hsts: null\n- host: api.unbabel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:22:55 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: unbabel.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n \
  \ - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unbabel/security/unbabel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Translation
- Localization
- Language Operations
- Lang Ops
- Machine Translation
- Human-in-the-loop
- Artificial Intelligence
---
