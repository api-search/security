---
api_specs:
- filename: degiro-config-api-openapi.yml
  format: yaml
  label: DEGIRO Config API
  slug: degiro-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-config-api-openapi.yml
- filename: degiro-login-api-openapi.yml
  format: yaml
  label: DEGIRO Login API
  slug: degiro-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-login-api-openapi.yml
- filename: degiro-pa-api-openapi.yml
  format: yaml
  label: DEGIRO Pa API
  slug: degiro-pa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-pa-api-openapi.yml
- filename: degiro-product-search-api-openapi.yml
  format: yaml
  label: DEGIRO Product Search API
  slug: degiro-product-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-product-search-api-openapi.yml
- filename: degiro-reporting-api-openapi.yml
  format: yaml
  label: DEGIRO Reporting API
  slug: degiro-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-reporting-api-openapi.yml
- filename: degiro-settings-api-openapi.yml
  format: yaml
  label: DEGIRO Settings API
  slug: degiro-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-settings-api-openapi.yml
- filename: degiro-trading-api-openapi.yml
  format: yaml
  label: DEGIRO Trading API
  slug: degiro-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degiro/openapi/degiro-trading-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: degiro.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: degiro.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.degiro.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 23:59:59 2027 GMT
  host: trader.degiro.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: charting.vwdservices.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DEGIRO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DEGIRO, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DEGIRO
provider_slug: degiro
slug: degiro-domain-security
source_filename: degiro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.degiro.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: trader.degiro.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: null\n- host: charting.vwdservices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: degiro.eu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - microsoft\n  mx: 2\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: degiro.nl\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/degiro/security/degiro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trading
- Brokerage
- Stocks
- ETFs
- Portfolio
- Market Data
- Finance
- Investing
- Financial Services
---
