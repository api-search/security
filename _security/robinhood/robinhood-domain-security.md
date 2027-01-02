---
api_specs:
- filename: robinhood-account-api-openapi.yml
  format: yaml
  label: Robinhood Account API
  slug: robinhood-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robinhood/openapi/robinhood-account-api-openapi.yml
- filename: robinhood-holdings-api-openapi.yml
  format: yaml
  label: Robinhood Holdings API
  slug: robinhood-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robinhood/openapi/robinhood-holdings-api-openapi.yml
- filename: robinhood-market-data-api-openapi.yml
  format: yaml
  label: Robinhood Market Data API
  slug: robinhood-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robinhood/openapi/robinhood-market-data-api-openapi.yml
- filename: robinhood-orders-api-openapi.yml
  format: yaml
  label: Robinhood Orders API
  slug: robinhood-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robinhood/openapi/robinhood-orders-api-openapi.yml
- filename: robinhood-trading-pairs-api-openapi.yml
  format: yaml
  label: Robinhood Trading Pairs API
  slug: robinhood-trading-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robinhood/openapi/robinhood-trading-pairs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:caa-group@robinhood.com"
  - 0 issue "amazonaws.com"
  - 0 issue "cloudflare.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: robinhood.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: May 26 13:31:11 2027 GMT
  host: robinhood.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 13:31:11 2027 GMT
  host: docs.robinhood.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: trading.robinhood.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Robinhood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Robinhood, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Robinhood
provider_slug: robinhood
slug: robinhood-domain-security
source_filename: robinhood-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robinhood.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 13:31:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.robinhood.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 13:31:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: trading.robinhood.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: robinhood.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:caa-group@robinhood.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"cloudflare.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robinhood/security/robinhood-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- Trading
- Brokerage
- Investing
- Financial Services
---
