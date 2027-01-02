---
api_specs:
- filename: wallbit-account-details-api-openapi.yml
  format: yaml
  label: Wallbit Account Details API
  slug: wallbit-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-account-details-api-openapi.yml
- filename: wallbit-api-key-api-openapi.yml
  format: yaml
  label: Wallbit API Key API
  slug: wallbit-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-api-key-api-openapi.yml
- filename: wallbit-assets-api-openapi.yml
  format: yaml
  label: Wallbit Assets API
  slug: wallbit-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-assets-api-openapi.yml
- filename: wallbit-balance-api-openapi.yml
  format: yaml
  label: Wallbit Balance API
  slug: wallbit-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-balance-api-openapi.yml
- filename: wallbit-cards-api-openapi.yml
  format: yaml
  label: Wallbit Cards API
  slug: wallbit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-cards-api-openapi.yml
- filename: wallbit-fees-api-openapi.yml
  format: yaml
  label: Wallbit Fees API
  slug: wallbit-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-fees-api-openapi.yml
- filename: wallbit-operations-api-openapi.yml
  format: yaml
  label: Wallbit Operations API
  slug: wallbit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-operations-api-openapi.yml
- filename: wallbit-rates-api-openapi.yml
  format: yaml
  label: Wallbit Rates API
  slug: wallbit-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-rates-api-openapi.yml
- filename: wallbit-trades-api-openapi.yml
  format: yaml
  label: Wallbit Trades API
  slug: wallbit-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-trades-api-openapi.yml
- filename: wallbit-transactions-api-openapi.yml
  format: yaml
  label: Wallbit Transactions API
  slug: wallbit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-transactions-api-openapi.yml
- filename: wallbit-wallets-api-openapi.yml
  format: yaml
  label: Wallbit Wallets API
  slug: wallbit-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: wallbit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 16 01:46:06 2027 GMT
  host: wallbit.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wallbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallbit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wallbit
provider_slug: wallbit
slug: wallbit-domain-security
source_filename: wallbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wallbit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:46:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wallbit.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wallbit/security/wallbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Neobank
- Fintech
- Investing
- Trading
- Stocks
- Payments
- Cards
- Cryptocurrency
- Agents
---
