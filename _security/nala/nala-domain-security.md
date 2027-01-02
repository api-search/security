---
api_specs:
- filename: nala-bank-api-openapi.yml
  format: yaml
  label: NALA Bank API
  slug: nala-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nala/openapi/nala-bank-api-openapi.yml
- filename: nala-lookup-api-openapi.yml
  format: yaml
  label: NALA Lookup API
  slug: nala-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nala/openapi/nala-lookup-api-openapi.yml
- filename: nala-payment-account-api-openapi.yml
  format: yaml
  label: NALA Payment Account API
  slug: nala-payment-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nala/openapi/nala-payment-account-api-openapi.yml
- filename: nala-payout-api-openapi.yml
  format: yaml
  label: NALA Payout API
  slug: nala-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nala/openapi/nala-payout-api-openapi.yml
- filename: nala-wallet-api-openapi.yml
  format: yaml
  label: NALA Wallet API
  slug: nala-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nala/openapi/nala-wallet-api-openapi.yml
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
  domain: nala.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rafiki.com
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
hosts:
- cert_expires: Feb 17 22:08:59 2027 GMT
  host: www.nala.com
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
- cert_expires: Feb 12 22:02:42 2027 GMT
  host: docs.rafiki.com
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
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: rest.prod.rafiki-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NALA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NALA, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NALA
provider_slug: nala
slug: nala-domain-security
source_filename: nala-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nala.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:08:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rafiki.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:02:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rest.prod.rafiki-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nala.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rafiki.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nala/security/nala-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Remittances
- Money Transfer
- Payouts
- Cross-Border Payments
- Mobile Money
- Stablecoins
- Africa
---
