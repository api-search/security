---
api_specs:
- filename: monta-authentication-api-openapi.yml
  format: yaml
  label: Monta Authentication API
  slug: monta-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monta/openapi/monta-authentication-api-openapi.yml
- filename: monta-charge-points-api-openapi.yml
  format: yaml
  label: Monta Charge Points API
  slug: monta-charge-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monta/openapi/monta-charge-points-api-openapi.yml
- filename: monta-charges-api-openapi.yml
  format: yaml
  label: Monta Charges API
  slug: monta-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monta/openapi/monta-charges-api-openapi.yml
- filename: monta-utilities-api-openapi.yml
  format: yaml
  label: Monta Utilities API
  slug: monta-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monta/openapi/monta-utilities-api-openapi.yml
- filename: monta-wallet-transactions-api-openapi.yml
  format: yaml
  label: Monta Wallet Transactions API
  slug: monta-wallet-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monta/openapi/monta-wallet-transactions-api-openapi.yml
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
  domain: monta.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: May 22 17:21:58 2027 GMT
  host: www.monta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 02:25:11 2027 GMT
  host: docs.public-api.monta.com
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
- cert_expires: Jan 21 08:08:29 2027 GMT
  host: public-api.monta.com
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
name: Monta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Monta
provider_slug: monta
slug: monta-domain-security
source_filename: monta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.monta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 17:21:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.public-api.monta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:25:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.monta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:08:29 2027 GMT\n  hsts: null\ndomains:\n- domain: monta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  -\
  \ microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monta/security/monta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- EV Charging
- Electric Vehicles
- Energy
- Mobility
---
