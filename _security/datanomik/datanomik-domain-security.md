---
api_specs:
- filename: datanomik-accounts-api-openapi.yml
  format: yaml
  label: Datanomik Accounts API
  slug: datanomik-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-accounts-api-openapi.yml
- filename: datanomik-applications-api-openapi.yml
  format: yaml
  label: Datanomik Applications API
  slug: datanomik-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-applications-api-openapi.yml
- filename: datanomik-balances-api-openapi.yml
  format: yaml
  label: Datanomik Balances API
  slug: datanomik-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-balances-api-openapi.yml
- filename: datanomik-general-owners-api-openapi.yml
  format: yaml
  label: Datanomik General Owners API
  slug: datanomik-general-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-general-owners-api-openapi.yml
- filename: datanomik-investments-api-openapi.yml
  format: yaml
  label: Datanomik Investments API
  slug: datanomik-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-investments-api-openapi.yml
- filename: datanomik-links-api-openapi.yml
  format: yaml
  label: Datanomik Links API
  slug: datanomik-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-links-api-openapi.yml
- filename: datanomik-payment-slips-api-openapi.yml
  format: yaml
  label: Datanomik Payment Slips API
  slug: datanomik-payment-slips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-payment-slips-api-openapi.yml
- filename: datanomik-payments-api-openapi.yml
  format: yaml
  label: Datanomik Payments API
  slug: datanomik-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-payments-api-openapi.yml
- filename: datanomik-pix-transactions-api-openapi.yml
  format: yaml
  label: Datanomik Pix Transactions API
  slug: datanomik-pix-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-pix-transactions-api-openapi.yml
- filename: datanomik-transactions-api-openapi.yml
  format: yaml
  label: Datanomik Transactions API
  slug: datanomik-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanomik/openapi/datanomik-transactions-api-openapi.yml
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
  domain: datanomik.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 15:29:11 2027 GMT
  host: datanomik.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 02:46:42 2027 GMT
  host: docs.datanomik.com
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
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.datanomik.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Datanomik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datanomik, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Datanomik
provider_slug: datanomik
slug: datanomik-domain-security
source_filename: datanomik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datanomik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:29:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.datanomik.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.datanomik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: datanomik.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datanomik/security/datanomik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Finance
- Open Banking
- Treasury Management
- Cash Management
- Payments
- Pix
- Financial Data
- Bank Connectivity
- Brazil
- Latin America
- Fintech
---
