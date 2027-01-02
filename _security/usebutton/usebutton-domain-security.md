---
api_specs:
- filename: usebutton-accounts-api-openapi.yml
  format: yaml
  label: Button Accounts API
  slug: usebutton-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-accounts-api-openapi.yml
- filename: usebutton-brands-api-api-openapi.yml
  format: yaml
  label: Button Brands Api
  slug: usebutton-brands-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-brands-api-api-openapi.yml
- filename: usebutton-create-api-openapi.yml
  format: yaml
  label: Button Create API
  slug: usebutton-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-create-api-openapi.yml
- filename: usebutton-links-api-api-openapi.yml
  format: yaml
  label: Button Links Api
  slug: usebutton-links-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-links-api-api-openapi.yml
- filename: usebutton-offers-api-openapi.yml
  format: yaml
  label: Button Offers API
  slug: usebutton-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-offers-api-openapi.yml
- filename: usebutton-transactions-api-openapi.yml
  format: yaml
  label: Button Transactions API
  slug: usebutton-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebutton/openapi/usebutton-transactions-api-openapi.yml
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
  domain: usebutton.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 22:54:39 2027 GMT
  host: usebutton.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 00:58:46 2027 GMT
  host: developer.usebutton.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.usebutton.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Button Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Button, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Button
provider_slug: usebutton
slug: usebutton-domain-security
source_filename: usebutton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebutton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:54:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.usebutton.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:58:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usebutton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usebutton.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebutton/security/usebutton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Mobile Commerce
- Affiliates
- Attribution
- Deep Linking
- Offers
- Publishers
- Retail
---
