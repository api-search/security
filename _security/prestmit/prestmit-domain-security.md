---
api_specs:
- filename: prestmit-bank-accounts-api-openapi.yml
  format: yaml
  label: Prestmit Bank Accounts API
  slug: prestmit-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-bank-accounts-api-openapi.yml
- filename: prestmit-general-api-openapi.yml
  format: yaml
  label: Prestmit General API
  slug: prestmit-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-general-api-openapi.yml
- filename: prestmit-gift-cards-buy-api-openapi.yml
  format: yaml
  label: Prestmit Gift Cards - Buy API
  slug: prestmit-gift-cards-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-gift-cards-buy-api-openapi.yml
- filename: prestmit-gift-cards-sell-api-openapi.yml
  format: yaml
  label: Prestmit Gift Cards - Sell API
  slug: prestmit-gift-cards-sell-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-gift-cards-sell-api-openapi.yml
- filename: prestmit-lookup-api-openapi.yml
  format: yaml
  label: Prestmit Lookup API
  slug: prestmit-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-lookup-api-openapi.yml
- filename: prestmit-wallet-api-openapi.yml
  format: yaml
  label: Prestmit Wallet API
  slug: prestmit-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prestmit/openapi/prestmit-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prestmit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 12:02:38 2027 GMT
  host: www.prestmit.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 07:39:22 2027 GMT
  host: prestmit.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 17:31:40 2027 GMT
  host: api.prestmit.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prestmit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prestmit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Prestmit
provider_slug: prestmit
slug: prestmit-domain-security
source_filename: prestmit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prestmit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 12:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: prestmit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:39:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prestmit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:31:40 2027 GMT\n  hsts: false\ndomains:\n- domain: prestmit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prestmit/security/prestmit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bills
- Cryptocurrency
- Fintech
- Gift Cards
- Payments
---
