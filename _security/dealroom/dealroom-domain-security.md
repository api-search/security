---
api_specs:
- filename: dealroom-aggregate-api-openapi.yml
  format: yaml
  label: Dealroom Aggregate API
  slug: dealroom-aggregate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-aggregate-api-openapi.yml
- filename: dealroom-companies-api-openapi.yml
  format: yaml
  label: Dealroom Companies API
  slug: dealroom-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-companies-api-openapi.yml
- filename: dealroom-discovery-api-openapi.yml
  format: yaml
  label: Dealroom Discovery API
  slug: dealroom-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-discovery-api-openapi.yml
- filename: dealroom-entities-api-openapi.yml
  format: yaml
  label: Dealroom Entities API
  slug: dealroom-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-entities-api-openapi.yml
- filename: dealroom-filters-api-openapi.yml
  format: yaml
  label: Dealroom Filters API
  slug: dealroom-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-filters-api-openapi.yml
- filename: dealroom-founders-api-openapi.yml
  format: yaml
  label: Dealroom Founders API
  slug: dealroom-founders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-founders-api-openapi.yml
- filename: dealroom-funds-api-openapi.yml
  format: yaml
  label: Dealroom Funds API
  slug: dealroom-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-funds-api-openapi.yml
- filename: dealroom-government-ngo-api-openapi.yml
  format: yaml
  label: Dealroom Government & NGO API
  slug: dealroom-government-ngo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-government-ngo-api-openapi.yml
- filename: dealroom-health-api-openapi.yml
  format: yaml
  label: Dealroom Health API
  slug: dealroom-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-health-api-openapi.yml
- filename: dealroom-investors-api-openapi.yml
  format: yaml
  label: Dealroom Investors API
  slug: dealroom-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-investors-api-openapi.yml
- filename: dealroom-jobs-api-openapi.yml
  format: yaml
  label: Dealroom Jobs API
  slug: dealroom-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-jobs-api-openapi.yml
- filename: dealroom-news-api-openapi.yml
  format: yaml
  label: Dealroom News API
  slug: dealroom-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-news-api-openapi.yml
- filename: dealroom-notes-api-openapi.yml
  format: yaml
  label: Dealroom Notes API
  slug: dealroom-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-notes-api-openapi.yml
- filename: dealroom-people-api-openapi.yml
  format: yaml
  label: Dealroom People API
  slug: dealroom-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-people-api-openapi.yml
- filename: dealroom-search-api-openapi.yml
  format: yaml
  label: Dealroom Search API
  slug: dealroom-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-search-api-openapi.yml
- filename: dealroom-transactions-api-openapi.yml
  format: yaml
  label: Dealroom Transactions API
  slug: dealroom-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-transactions-api-openapi.yml
- filename: dealroom-universities-api-openapi.yml
  format: yaml
  label: Dealroom Universities API
  slug: dealroom-universities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-universities-api-openapi.yml
- filename: dealroom-valuations-api-openapi.yml
  format: yaml
  label: Dealroom Valuations API
  slug: dealroom-valuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-valuations-api-openapi.yml
- filename: dealroom-time-series-api-openapi.yml
  format: yaml
  label: Dealroom Time Series API
  slug: dealroom-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dealroom.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dealroom.app
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 12 10:44:50 2027 GMT
  host: dealroom.co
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
- cert_expires: Feb  1 23:02:36 2027 GMT
  host: developers.dealroom.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 21 09:06:09 2027 GMT
  host: api.dealroom.app
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dealroom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dealroom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Dealroom
provider_slug: dealroom
slug: dealroom-domain-security
source_filename: dealroom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dealroom.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 10:44:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.dealroom.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:02:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dealroom.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:06:09 2027 GMT\n  hsts: null\ndomains:\n- domain: dealroom.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  -\
  \ 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dealroom.app\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dealroom/security/dealroom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
