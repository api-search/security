---
api_specs:
- filename: sanctions-io-account-management-api-openapi.yml
  format: yaml
  label: sanctions.io Account Management API
  slug: sanctions-io-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-account-management-api-openapi.yml
- filename: sanctions-io-adverse-media-api-openapi.yml
  format: yaml
  label: sanctions.io Adverse Media API
  slug: sanctions-io-adverse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-adverse-media-api-openapi.yml
- filename: sanctions-io-batch-screening-api-openapi.yml
  format: yaml
  label: sanctions.io Batch Screening API
  slug: sanctions-io-batch-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-batch-screening-api-openapi.yml
- filename: sanctions-io-data-sources-api-openapi.yml
  format: yaml
  label: sanctions.io Data Sources API
  slug: sanctions-io-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-data-sources-api-openapi.yml
- filename: sanctions-io-monitoring-api-openapi.yml
  format: yaml
  label: sanctions.io Monitoring API
  slug: sanctions-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-monitoring-api-openapi.yml
- filename: sanctions-io-screening-api-openapi.yml
  format: yaml
  label: sanctions.io Screening API
  slug: sanctions-io-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctions-io/openapi/sanctions-io-screening-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sanctions.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Mar 17 14:03:24 2027 GMT
  host: www.sanctions.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 11:28:59 2027 GMT
  host: api-docs.sanctions.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.sanctions.io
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
name: sanctions.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sanctions.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: sanctions.io
provider_slug: sanctions-io
slug: sanctions-io-domain-security
source_filename: sanctions-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sanctions.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 14:03:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-docs.sanctions.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sanctions.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sanctions.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sanctions-io/security/sanctions-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AML
- Sanctions Screening
- Compliance
- PEP Screening
- Watchlist
- KYC
- RegTech
---
