---
api_specs:
- filename: snaptrade-account-information-api-openapi.yml
  format: yaml
  label: SnapTrade Account Information API
  slug: snaptrade-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-account-information-api-openapi.yml
- filename: snaptrade-api-status-api-openapi.yml
  format: yaml
  label: SnapTrade API Status API
  slug: snaptrade-api-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-api-status-api-openapi.yml
- filename: snaptrade-authentication-api-openapi.yml
  format: yaml
  label: SnapTrade Authentication API
  slug: snaptrade-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-authentication-api-openapi.yml
- filename: snaptrade-connections-api-openapi.yml
  format: yaml
  label: SnapTrade Connections API
  slug: snaptrade-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-connections-api-openapi.yml
- filename: snaptrade-management-api-openapi.yml
  format: yaml
  label: SnapTrade Management API
  slug: snaptrade-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-management-api-openapi.yml
- filename: snaptrade-reference-data-api-openapi.yml
  format: yaml
  label: SnapTrade Reference Data API
  slug: snaptrade-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-reference-data-api-openapi.yml
- filename: snaptrade-trading-api-openapi.yml
  format: yaml
  label: SnapTrade Trading API
  slug: snaptrade-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaptrade/openapi/snaptrade-trading-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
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
  domain: snaptrade.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - slack
hosts:
- cert_expires: Apr 30 08:30:47 2027 GMT
  host: snaptrade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: docs.snaptrade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.snaptrade.com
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
name: SnapTrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapTrade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SnapTrade
provider_slug: snaptrade
slug: snaptrade-domain-security
source_filename: snaptrade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snaptrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 08:30:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.snaptrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.snaptrade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snaptrade.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  -\
  \ google\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaptrade/security/snaptrade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Brokerage
- Trading
---
