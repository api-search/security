---
api_specs:
- filename: fdic-demographics-api-openapi.yml
  format: yaml
  label: FDIC Demographics API
  slug: fdic-demographics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-demographics-api-openapi.yml
- filename: fdic-failures-api-openapi.yml
  format: yaml
  label: FDIC Failures API
  slug: fdic-failures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-failures-api-openapi.yml
- filename: fdic-financials-api-openapi.yml
  format: yaml
  label: FDIC Financials API
  slug: fdic-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-financials-api-openapi.yml
- filename: fdic-historical-api-openapi.yml
  format: yaml
  label: FDIC Historical API
  slug: fdic-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-historical-api-openapi.yml
- filename: fdic-history-api-openapi.yml
  format: yaml
  label: FDIC History API
  slug: fdic-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-history-api-openapi.yml
- filename: fdic-structure-api-openapi.yml
  format: yaml
  label: FDIC Structure API
  slug: fdic-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-structure-api-openapi.yml
- filename: fdic-summary-of-deposits-api-openapi.yml
  format: yaml
  label: FDIC Summary of Deposits API
  slug: fdic-summary-of-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fdic/openapi/fdic-summary-of-deposits-api-openapi.yml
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
  dnssec_validated: true
  domain: fdic.gov
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 11:21:37 2027 GMT
  host: www.fdic.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 21:21:20 2027 GMT
  host: banks.data.fdic.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 13:21:00 2027 GMT
  host: api.fdic.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FDIC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FDIC, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FDIC
provider_slug: fdic
slug: fdic-domain-security
source_filename: fdic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fdic.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:21:37 2027 GMT\n  hsts: null\n- host: banks.data.fdic.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fdic.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:21:00 2027 GMT\n  hsts: null\ndomains:\n- domain: fdic.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - docusign\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fdic/security/fdic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Finance
- Government
- FDIC
- Financial Data
- Bank Data
- Regulatory
---
