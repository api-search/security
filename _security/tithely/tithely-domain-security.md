---
api_specs:
- filename: tithely-accounts-api-openapi.yml
  format: yaml
  label: Tithe.ly Accounts API
  slug: tithely-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-accounts-api-openapi.yml
- filename: tithely-mail-api-openapi.yml
  format: yaml
  label: Tithe.ly Mail API
  slug: tithely-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-mail-api-openapi.yml
- filename: tithely-organizations-api-openapi.yml
  format: yaml
  label: Tithe.ly Organizations API
  slug: tithely-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-organizations-api-openapi.yml
- filename: tithely-payment-categories-api-openapi.yml
  format: yaml
  label: Tithe.ly Payment Categories API
  slug: tithely-payment-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-payment-categories-api-openapi.yml
- filename: tithely-payments-api-openapi.yml
  format: yaml
  label: Tithe.ly Payments API
  slug: tithely-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-payments-api-openapi.yml
- filename: tithely-transactions-api-openapi.yml
  format: yaml
  label: Tithe.ly Transactions API
  slug: tithely-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tithely/openapi/tithely-transactions-api-openapi.yml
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
  domain: tithe.ly
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tithelydev.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 05:02:05 2027 GMT
  host: get.tithe.ly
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: tithe.ly
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: tithelydev.com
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
name: Tithe.ly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tithe.ly, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tithe.ly
provider_slug: tithely
slug: tithely-domain-security
source_filename: tithely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: get.tithe.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tithe.ly\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tithelydev.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tithe.ly\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tithelydev.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tithely/security/tithely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Church Giving
- Donations
- Fundraising
- Payments
- Non-Profit
- ChMS
- Faith
---
