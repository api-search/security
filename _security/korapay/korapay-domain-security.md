---
api_specs:
- filename: korapay-balances-api-openapi.yml
  format: yaml
  label: Kora Balances API
  slug: korapay-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-balances-api-openapi.yml
- filename: korapay-charges-api-openapi.yml
  format: yaml
  label: Kora Charges API
  slug: korapay-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-charges-api-openapi.yml
- filename: korapay-currency-conversion-api-openapi.yml
  format: yaml
  label: Kora Currency Conversion API
  slug: korapay-currency-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-currency-conversion-api-openapi.yml
- filename: korapay-misc-api-openapi.yml
  format: yaml
  label: Kora Misc API
  slug: korapay-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-misc-api-openapi.yml
- filename: korapay-payouts-api-openapi.yml
  format: yaml
  label: Kora Payouts API
  slug: korapay-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-payouts-api-openapi.yml
- filename: korapay-refunds-api-openapi.yml
  format: yaml
  label: Kora Refunds API
  slug: korapay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-refunds-api-openapi.yml
- filename: korapay-virtual-bank-accounts-api-openapi.yml
  format: yaml
  label: Kora Virtual Bank Accounts API
  slug: korapay-virtual-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/korapay/openapi/korapay-virtual-bank-accounts-api-openapi.yml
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
  dnssec_validated: false
  domain: korahq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: korapay.com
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
  - google
  - microsoft
  - postman
  - slack
hosts:
- cert_expires: Mar  5 06:58:01 2027 GMT
  host: www.korahq.com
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
- cert_expires: Feb 25 03:06:12 2027 GMT
  host: developers.korapay.com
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
- cert_expires: Feb 21 10:57:44 2027 GMT
  host: api.korapay.com
  hsts: true
  hsts_max_age: 31536000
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
name: Kora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kora, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kora
provider_slug: korapay
slug: korapay-domain-security
source_filename: korapay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.korahq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:58:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.korapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:06:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.korapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:57:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: korahq.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: korapay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/korapay/security/korapay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Payment Gateway
- Africa
- Nigeria
- Collection
- Payouts
- Disbursements
- Virtual Bank Account
- Cards
- Fintech
---
