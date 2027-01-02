---
api_specs:
- filename: dutchie-openapi-generated.yml
  format: yaml
  label: Dutchie API
  slug: dutchie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dutchie/openapi/_ae-authored/dutchie-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dutchie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - miro
  - openai
hosts:
- cert_expires: Feb 14 19:34:05 2027 GMT
  host: dutchie.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 03:31:32 2027 GMT
  host: plus.dutchie.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:52:47 2027 GMT
  host: docs.dutchie.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dutchie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dutchie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dutchie
provider_slug: dutchie
slug: dutchie-domain-security
source_filename: dutchie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dutchie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:34:05 2027 GMT\n  hsts: null\n- host: plus.dutchie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:31:32 2027 GMT\n  hsts: null\n- host: docs.dutchie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:52:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dutchie.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dutchie/security/dutchie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cannabis
- Dispensary
- Retail
- E-Commerce
- Point-of-Sale
- Headless Commerce
- GraphQL
- Menus
- Checkout
---
