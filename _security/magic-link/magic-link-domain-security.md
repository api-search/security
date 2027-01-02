---
api_specs:
- filename: magic-link-client-api-openapi.yml
  format: yaml
  label: Magic Client API
  slug: magic-link-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magic-link/openapi/magic-link-client-api-openapi.yml
- filename: magic-link-users-api-openapi.yml
  format: yaml
  label: Magic Users API
  slug: magic-link-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magic-link/openapi/magic-link-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: magic.link
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Jan 25 18:15:48 2027 GMT
  host: magic.link
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 21:43:24 2027 GMT
  host: api.magic.link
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
- cert_expires: Jan 25 18:15:48 2027 GMT
  host: api.toaster.magic.link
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
name: Magic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Magic
provider_slug: magic-link
slug: magic-link-domain-security
source_filename: magic-link-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magic.link\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:15:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.magic.link\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:43:24 2027 GMT\n  hsts: null\n- host: api.toaster.magic.link\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:15:48 2027 GMT\n  hsts: null\ndomains:\n- domain: magic.link\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magic-link/security/magic-link-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- Wallets
- Authentication
- Embedded Wallets
- MPC
---
