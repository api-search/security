---
api_specs:
- filename: contasimples-accounts-api-openapi.yml
  format: yaml
  label: Contasimples Accounts API
  slug: contasimples-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-accounts-api-openapi.yml
- filename: contasimples-attachments-api-openapi.yml
  format: yaml
  label: Contasimples Attachments API
  slug: contasimples-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-attachments-api-openapi.yml
- filename: contasimples-categories-api-openapi.yml
  format: yaml
  label: Contasimples Categories API
  slug: contasimples-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-categories-api-openapi.yml
- filename: contasimples-cost-centers-api-openapi.yml
  format: yaml
  label: Contasimples Cost Centers API
  slug: contasimples-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-cost-centers-api-openapi.yml
- filename: contasimples-credit-cards-api-openapi.yml
  format: yaml
  label: Contasimples Credit Cards API
  slug: contasimples-credit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-credit-cards-api-openapi.yml
- filename: contasimples-oauth-api-openapi.yml
  format: yaml
  label: Contasimples OAuth API
  slug: contasimples-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-oauth-api-openapi.yml
- filename: contasimples-statements-api-openapi.yml
  format: yaml
  label: Contasimples Statements API
  slug: contasimples-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-statements-api-openapi.yml
- filename: contasimples-suppliers-api-openapi.yml
  format: yaml
  label: Contasimples Suppliers API
  slug: contasimples-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-suppliers-api-openapi.yml
- filename: contasimples-users-api-openapi.yml
  format: yaml
  label: Contasimples Users API
  slug: contasimples-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contasimples/openapi/contasimples-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: contasimples.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  9 20:29:09 2027 GMT
  host: contasimples.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:21:24 2027 GMT
  host: developers.contasimples.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 00:33:14 2027 GMT
  host: api-sandbox.contasimples.com
  hsts: null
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
name: Contasimples Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contasimples, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Contasimples
provider_slug: contasimples
slug: contasimples-domain-security
source_filename: contasimples-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contasimples.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:29:09 2027 GMT\n  hsts: false\n- host: developers.contasimples.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:21:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-sandbox.contasimples.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:33:14 2027 GMT\n  hsts: null\ndomains:\n- domain: contasimples.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - slack\n  - stripe\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contasimples/security/contasimples-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
