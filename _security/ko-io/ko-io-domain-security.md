---
api_specs:
- filename: ko-io-account-api-openapi.yml
  format: yaml
  label: ko.io Account API
  slug: ko-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-account-api-openapi.yml
- filename: ko-io-bulk-api-openapi.yml
  format: yaml
  label: ko.io Bulk API
  slug: ko-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-bulk-api-openapi.yml
- filename: ko-io-congress-api-openapi.yml
  format: yaml
  label: ko.io Congress API
  slug: ko-io-congress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-congress-api-openapi.yml
- filename: ko-io-crypto-api-openapi.yml
  format: yaml
  label: ko.io Crypto API
  slug: ko-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-crypto-api-openapi.yml
- filename: ko-io-dashboards-api-openapi.yml
  format: yaml
  label: ko.io Dashboards API
  slug: ko-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-dashboards-api-openapi.yml
- filename: ko-io-europe-api-openapi.yml
  format: yaml
  label: ko.io Europe API
  slug: ko-io-europe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-europe-api-openapi.yml
- filename: ko-io-filings-api-openapi.yml
  format: yaml
  label: ko.io Filings API
  slug: ko-io-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-filings-api-openapi.yml
- filename: ko-io-funds-api-openapi.yml
  format: yaml
  label: ko.io Funds API
  slug: ko-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-funds-api-openapi.yml
- filename: ko-io-government-contracts-api-openapi.yml
  format: yaml
  label: ko.io Government contracts API
  slug: ko-io-government-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-government-contracts-api-openapi.yml
- filename: ko-io-insiders-api-openapi.yml
  format: yaml
  label: ko.io Insiders API
  slug: ko-io-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-insiders-api-openapi.yml
- filename: ko-io-institutions-api-openapi.yml
  format: yaml
  label: ko.io Institutions API
  slug: ko-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-institutions-api-openapi.yml
- filename: ko-io-macro-api-openapi.yml
  format: yaml
  label: ko.io Macro API
  slug: ko-io-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-macro-api-openapi.yml
- filename: ko-io-meta-api-openapi.yml
  format: yaml
  label: ko.io Meta API
  slug: ko-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-meta-api-openapi.yml
- filename: ko-io-research-api-openapi.yml
  format: yaml
  label: ko.io Research API
  slug: ko-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-research-api-openapi.yml
- filename: ko-io-search-api-openapi.yml
  format: yaml
  label: ko.io Search API
  slug: ko-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-search-api-openapi.yml
- filename: ko-io-sec-filings-api-openapi.yml
  format: yaml
  label: ko.io SEC Filings API
  slug: ko-io-sec-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-sec-filings-api-openapi.yml
- filename: ko-io-short-data-api-openapi.yml
  format: yaml
  label: ko.io Short Data API
  slug: ko-io-short-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-short-data-api-openapi.yml
- filename: ko-io-stocks-api-openapi.yml
  format: yaml
  label: ko.io Stocks API
  slug: ko-io-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-stocks-api-openapi.yml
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
  domain: ko.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 27 17:29:49 2027 GMT
  host: ko.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:30:50 2027 GMT
  host: api.ko.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ko.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ko.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ko.io
provider_slug: ko-io
slug: ko-io-domain-security
source_filename: ko-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ko.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:29:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ko.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:30:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ko.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ko-io/security/ko-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data
- Finance
- SEC
- Analytics
- Company
---
