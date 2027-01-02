---
api_specs:
- filename: charles-schwab-accounts-api-openapi.yml
  format: yaml
  label: Charles Schwab Accounts API
  slug: charles-schwab-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-accounts-api-openapi.yml
- filename: charles-schwab-instruments-api-openapi.yml
  format: yaml
  label: Charles Schwab Instruments API
  slug: charles-schwab-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-instruments-api-openapi.yml
- filename: charles-schwab-market-hours-api-openapi.yml
  format: yaml
  label: Charles Schwab Market Hours API
  slug: charles-schwab-market-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-market-hours-api-openapi.yml
- filename: charles-schwab-movers-api-openapi.yml
  format: yaml
  label: Charles Schwab Movers API
  slug: charles-schwab-movers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-movers-api-openapi.yml
- filename: charles-schwab-options-api-openapi.yml
  format: yaml
  label: Charles Schwab Options API
  slug: charles-schwab-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-options-api-openapi.yml
- filename: charles-schwab-orders-api-openapi.yml
  format: yaml
  label: Charles Schwab Orders API
  slug: charles-schwab-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-orders-api-openapi.yml
- filename: charles-schwab-price-history-api-openapi.yml
  format: yaml
  label: Charles Schwab Price History API
  slug: charles-schwab-price-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-price-history-api-openapi.yml
- filename: charles-schwab-quotes-api-openapi.yml
  format: yaml
  label: Charles Schwab Quotes API
  slug: charles-schwab-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-quotes-api-openapi.yml
- filename: charles-schwab-transactions-api-openapi.yml
  format: yaml
  label: Charles Schwab Transactions API
  slug: charles-schwab-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-transactions-api-openapi.yml
- filename: charles-schwab-user-preferences-api-openapi.yml
  format: yaml
  label: Charles Schwab User Preferences API
  slug: charles-schwab-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles-schwab/openapi/charles-schwab-user-preferences-api-openapi.yml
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
  domain: schwab.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: schwabapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: www.schwab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: developer.schwab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: api.schwabapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Charles Schwab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Charles Schwab, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Charles Schwab
provider_slug: charles-schwab
slug: charles-schwab-domain-security
source_filename: charles-schwab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.schwab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.schwab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.schwabapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: schwab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: schwabapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charles-schwab/security/charles-schwab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Account
- Banking
- Brokerage
- Financial Services
- Investing
- Market Data
- OAuth
- Order
- Trading
- Fortune 500
- Wealth Management
- Authentication
---
