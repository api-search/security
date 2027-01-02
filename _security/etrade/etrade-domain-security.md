---
api_specs:
- filename: etrade-accounts-api-openapi.yml
  format: yaml
  label: Etrade Accounts API
  slug: etrade-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etrade/openapi/etrade-accounts-api-openapi.yml
- filename: etrade-market-api-openapi.yml
  format: yaml
  label: Etrade Market API
  slug: etrade-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etrade/openapi/etrade-market-api-openapi.yml
- filename: etrade-order-api-openapi.yml
  format: yaml
  label: Etrade Order API
  slug: etrade-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etrade/openapi/etrade-order-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 iodef "mailto:domains@etrade.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: etrade.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: etrade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: us.etrade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: developer.etrade.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Etrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Etrade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Etrade
provider_slug: etrade
slug: etrade-domain-security
source_filename: etrade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: etrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.etrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.etrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: etrade.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:domains@etrade.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/etrade/security/etrade-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Bonds
- Brokerage
- Finance
- Futures
- Options
- Stocks
- Trading
- Financial Services
---
