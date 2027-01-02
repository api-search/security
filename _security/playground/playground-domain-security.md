---
api_specs:
- filename: playground-auth-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Auth API
  slug: playground-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-auth-api-openapi.yml
- filename: playground-avatars-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Avatars API
  slug: playground-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-avatars-api-openapi.yml
- filename: playground-comments-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Comments API
  slug: playground-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-comments-api-openapi.yml
- filename: playground-custom-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Custom API
  slug: playground-custom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-custom-api-openapi.yml
- filename: playground-posts-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Posts API
  slug: playground-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-posts-api-openapi.yml
- filename: playground-session-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Session API
  slug: playground-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-session-api-openapi.yml
- filename: playground-thumbnails-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Thumbnails API
  slug: playground-thumbnails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-thumbnails-api-openapi.yml
- filename: playground-users-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service Users API
  slug: playground-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-users-api-openapi.yml
- filename: playground-to-dos-api-openapi.yml
  format: yaml
  label: Playground API — Free Stateful Mock REST & GraphQL Service To Dos API
  slug: playground-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playground/openapi/playground-to-dos-api-openapi.yml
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
  domain: nileslabs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 23:38:25 2027 GMT
  host: playground.nileslabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: playground-api-backend.vercel.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Playground API — Free Stateful Mock REST & GraphQL Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playground API — Free Stateful Mock REST & GraphQL Service, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Playground API — Free Stateful Mock REST & GraphQL Service
provider_slug: playground
slug: playground-domain-security
source_filename: playground-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playground.nileslabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:38:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: playground-api-backend.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nileslabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx:\
  \ 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playground/security/playground-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- Testing
- Mock API
- Api Sandbox
- REST
- GraphQL
- E2E Testing
---
