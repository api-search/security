---
api_specs:
- filename: medium-authorization-api-openapi.yml
  format: yaml
  label: medium Authorization API
  slug: medium-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-authorization-api-openapi.yml
- filename: medium-images-api-openapi.yml
  format: yaml
  label: medium Images API
  slug: medium-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-images-api-openapi.yml
- filename: medium-posts-api-openapi.yml
  format: yaml
  label: medium Posts API
  slug: medium-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-posts-api-openapi.yml
- filename: medium-publications-api-openapi.yml
  format: yaml
  label: medium Publications API
  slug: medium-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-publications-api-openapi.yml
- filename: medium-tokens-api-openapi.yml
  format: yaml
  label: medium Tokens API
  slug: medium-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-tokens-api-openapi.yml
- filename: medium-users-api-openapi.yml
  format: yaml
  label: medium Users API
  slug: medium-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medium/openapi/medium-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medium.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 21:58:15 2027 GMT
  host: medium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 21:58:15 2027 GMT
  host: api.medium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Medium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medium, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Medium
provider_slug: medium
slug: medium-domain-security
source_filename: medium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:58:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.medium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:58:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: medium.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medium/security/medium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Publishing
- Content
- Blogging
- Media
- Social
- Writing
- OAuth
- Deprecated API
- Authentication
---
