---
api_specs:
- filename: mattermark-companies-api-openapi.yml
  format: yaml
  label: Mattermark Companies API
  slug: mattermark-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-companies-api-openapi.yml
- filename: mattermark-complex-queries-api-openapi.yml
  format: yaml
  label: Mattermark Complex Queries API
  slug: mattermark-complex-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-complex-queries-api-openapi.yml
- filename: mattermark-funding-events-api-openapi.yml
  format: yaml
  label: Mattermark Funding Events API
  slug: mattermark-funding-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-funding-events-api-openapi.yml
- filename: mattermark-investors-api-openapi.yml
  format: yaml
  label: Mattermark Investors API
  slug: mattermark-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-investors-api-openapi.yml
- filename: mattermark-search-api-openapi.yml
  format: yaml
  label: Mattermark Search API
  slug: mattermark-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-search-api-openapi.yml
- filename: mattermark-utilities-api-openapi.yml
  format: yaml
  label: Mattermark Utilities API
  slug: mattermark-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermark/openapi/mattermark-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mattermark.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 23:18:59 2027 GMT
  host: mattermark.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.mattermark.com
  https: false
  https_record:
    present: false
- host: eapi.mattermark.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mattermark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mattermark, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mattermark
provider_slug: mattermark
slug: mattermark-domain-security
source_filename: mattermark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mattermark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:18:59 2027 GMT\n  hsts: false\n- host: developer.mattermark.com\n  https_record:\n    present: false\n  https: false\n- host: eapi.mattermark.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mattermark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mattermark/security/mattermark-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Business Intelligence
- Company Data
- Investor
- Funding
- Sales Intelligence
- Market Research
---
