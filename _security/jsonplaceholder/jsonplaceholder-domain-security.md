---
api_specs:
- filename: jsonplaceholder-albums-api-openapi.yml
  format: yaml
  label: JSONPlaceholder Albums API
  slug: jsonplaceholder-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-albums-api-openapi.yml
- filename: jsonplaceholder-comments-api-openapi.yml
  format: yaml
  label: JSONPlaceholder Comments API
  slug: jsonplaceholder-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-comments-api-openapi.yml
- filename: jsonplaceholder-photos-api-openapi.yml
  format: yaml
  label: JSONPlaceholder Photos API
  slug: jsonplaceholder-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-photos-api-openapi.yml
- filename: jsonplaceholder-posts-api-openapi.yml
  format: yaml
  label: JSONPlaceholder Posts API
  slug: jsonplaceholder-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-posts-api-openapi.yml
- filename: jsonplaceholder-users-api-openapi.yml
  format: yaml
  label: JSONPlaceholder Users API
  slug: jsonplaceholder-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-users-api-openapi.yml
- filename: jsonplaceholder-to-dos-api-openapi.yml
  format: yaml
  label: JSONPlaceholder To Dos API
  slug: jsonplaceholder-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonplaceholder/openapi/jsonplaceholder-to-dos-api-openapi.yml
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
  domain: typicode.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 03:53:50 2027 GMT
  host: jsonplaceholder.typicode.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JSONPlaceholder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JSONPlaceholder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: JSONPlaceholder
provider_slug: jsonplaceholder
slug: jsonplaceholder-domain-security
source_filename: jsonplaceholder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jsonplaceholder.typicode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 03:53:50 2027 GMT\n  hsts: false\ndomains:\n- domain: typicode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jsonplaceholder/security/jsonplaceholder-domain-security.yml
summary_line: TLSv1.3
tags:
- Development
- Testing
- Prototyping
- Fake API
- Open Source
- REST
---
