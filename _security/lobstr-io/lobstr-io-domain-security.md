---
api_specs:
- filename: lobstr-io-accounts-api-openapi.yml
  format: yaml
  label: lobstr.io Accounts API
  slug: lobstr-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-accounts-api-openapi.yml
- filename: lobstr-io-balance-api-openapi.yml
  format: yaml
  label: lobstr.io Balance API
  slug: lobstr-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-balance-api-openapi.yml
- filename: lobstr-io-catalog-api-openapi.yml
  format: yaml
  label: lobstr.io Catalog API
  slug: lobstr-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-catalog-api-openapi.yml
- filename: lobstr-io-feedback-api-openapi.yml
  format: yaml
  label: lobstr.io Feedback API
  slug: lobstr-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-feedback-api-openapi.yml
- filename: lobstr-io-oauth-api-openapi.yml
  format: yaml
  label: lobstr.io OAuth API
  slug: lobstr-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-oauth-api-openapi.yml
- filename: lobstr-io-run-api-openapi.yml
  format: yaml
  label: lobstr.io Run API
  slug: lobstr-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-run-api-openapi.yml
- filename: lobstr-io-runs-api-openapi.yml
  format: yaml
  label: lobstr.io Runs API
  slug: lobstr-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lobstr.io
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  2 15:08:30 2027 GMT
  host: www.lobstr.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:50:07 2027 GMT
  host: docs.lobstr.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 10:01:58 2027 GMT
  host: api.lobstr.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: lobstr.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lobstr.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: lobstr.io
provider_slug: lobstr-io
slug: lobstr-io-domain-security
source_filename: lobstr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lobstr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:08:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lobstr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:50:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lobstr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:01:58 2027 GMT\n  hsts: null\ndomains:\n- domain: lobstr.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lobstr-io/security/lobstr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Extraction
- Web Scraping
- AI Integration
- JSON:API
- MCP
---
