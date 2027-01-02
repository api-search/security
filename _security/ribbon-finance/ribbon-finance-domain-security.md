---
api_specs:
- filename: ribbon-finance-account-api-openapi.yml
  format: yaml
  label: Ribbon Finance Account API
  slug: ribbon-finance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-account-api-openapi.yml
- filename: ribbon-finance-api-keys-api-openapi.yml
  format: yaml
  label: Ribbon Finance API Keys API
  slug: ribbon-finance-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-api-keys-api-openapi.yml
- filename: ribbon-finance-instruments-api-openapi.yml
  format: yaml
  label: Ribbon Finance Instruments API
  slug: ribbon-finance-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-instruments-api-openapi.yml
- filename: ribbon-finance-market-data-api-openapi.yml
  format: yaml
  label: Ribbon Finance Market Data API
  slug: ribbon-finance-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-market-data-api-openapi.yml
- filename: ribbon-finance-orders-api-openapi.yml
  format: yaml
  label: Ribbon Finance Orders API
  slug: ribbon-finance-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-orders-api-openapi.yml
- filename: ribbon-finance-positions-api-openapi.yml
  format: yaml
  label: Ribbon Finance Positions API
  slug: ribbon-finance-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-positions-api-openapi.yml
- filename: ribbon-finance-statistics-api-openapi.yml
  format: yaml
  label: Ribbon Finance Statistics API
  slug: ribbon-finance-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-statistics-api-openapi.yml
- filename: ribbon-finance-trade-history-api-openapi.yml
  format: yaml
  label: Ribbon Finance Trade History API
  slug: ribbon-finance-trade-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbon-finance/openapi/ribbon-finance-trade-history-api-openapi.yml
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
  dnssec_validated: true
  domain: ribbon.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aevo.xyz
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 01:06:14 2027 GMT
  host: www.ribbon.finance
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 14:54:49 2027 GMT
  host: api-docs.aevo.xyz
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
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: ws.aevo.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ribbon Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ribbon Finance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ribbon Finance
provider_slug: ribbon-finance
slug: ribbon-finance-domain-security
source_filename: ribbon-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ribbon.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:06:14 2027 GMT\n  hsts: null\n- host: api-docs.aevo.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:54:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ws.aevo.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ribbon.finance\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: aevo.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ribbon-finance/security/ribbon-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Finance
- Options
- Structured Products
- Ethereum
- Layer 2
- Vault
- Perpetuals
- Yield
---
