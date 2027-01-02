---
api_specs:
- filename: revdoku-com-accounts-api-openapi.yml
  format: yaml
  label: Revdoku Accounts API
  slug: revdoku-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-accounts-api-openapi.yml
- filename: revdoku-com-authentication-api-openapi.yml
  format: yaml
  label: Revdoku Authentication API
  slug: revdoku-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-authentication-api-openapi.yml
- filename: revdoku-com-buckets-api-openapi.yml
  format: yaml
  label: Revdoku Buckets API
  slug: revdoku-com-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-buckets-api-openapi.yml
- filename: revdoku-com-events-api-openapi.yml
  format: yaml
  label: Revdoku Events API
  slug: revdoku-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-events-api-openapi.yml
- filename: revdoku-com-files-api-openapi.yml
  format: yaml
  label: Revdoku Files API
  slug: revdoku-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-files-api-openapi.yml
- filename: revdoku-com-github-api-openapi.yml
  format: yaml
  label: Revdoku GitHub API
  slug: revdoku-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-github-api-openapi.yml
- filename: revdoku-com-publications-api-openapi.yml
  format: yaml
  label: Revdoku Publications API
  slug: revdoku-com-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-publications-api-openapi.yml
- filename: revdoku-com-tickets-api-openapi.yml
  format: yaml
  label: Revdoku Tickets API
  slug: revdoku-com-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revdoku-com/openapi/revdoku-com-tickets-api-openapi.yml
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
  domain: revdoku.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 18 01:24:48 2027 GMT
  host: revdoku.com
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
- cert_expires: Mar  9 14:11:42 2027 GMT
  host: docs.revdoku.com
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
- cert_expires: Mar  4 10:18:51 2027 GMT
  host: api.revdoku.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Revdoku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revdoku, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Revdoku
provider_slug: revdoku-com
slug: revdoku-com-domain-security
source_filename: revdoku-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revdoku.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:24:48 2027 GMT\n  hsts: false\n- host: docs.revdoku.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:11:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.revdoku.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:18:51 2027 GMT\n  hsts: null\ndomains:\n- domain: revdoku.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revdoku-com/security/revdoku-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Documentation
- Artificial Intelligence
- API Portal
- OpenAPI
- Developer Tools
---
