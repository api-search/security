---
api_specs:
- filename: jokeapi-jokes-api-openapi.yml
  format: yaml
  label: JokeAPI Jokes API
  slug: jokeapi-jokes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jokeapi/openapi/jokeapi-jokes-api-openapi.yml
- filename: jokeapi-metadata-api-openapi.yml
  format: yaml
  label: JokeAPI Metadata API
  slug: jokeapi-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jokeapi/openapi/jokeapi-metadata-api-openapi.yml
- filename: jokeapi-system-api-openapi.yml
  format: yaml
  label: JokeAPI System API
  slug: jokeapi-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jokeapi/openapi/jokeapi-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jokeapi.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sv443.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 04:10:43 2027 GMT
  host: jokeapi.dev
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  3 04:10:43 2027 GMT
  host: v2.jokeapi.dev
  hsts: null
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
- cert_expires: Jan 21 17:35:12 2027 GMT
  host: sv443.net
  hsts: true
  hsts_max_age: 31536000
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
name: JokeAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JokeAPI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: JokeAPI
provider_slug: jokeapi
slug: jokeapi-domain-security
source_filename: jokeapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jokeapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:10:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: v2.jokeapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:10:43 2027 GMT\n  hsts: null\n- host: sv443.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:35:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jokeapi.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sv443.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jokeapi/security/jokeapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Jokes
- Humor
- Entertainment
- Open Source
- REST API
- Public APIs
---
