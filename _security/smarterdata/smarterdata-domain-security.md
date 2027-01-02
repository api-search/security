---
api_specs:
- filename: smarterdata-account-api-openapi.yml
  format: yaml
  label: Smarter Data Account API
  slug: smarterdata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-account-api-openapi.yml
- filename: smarterdata-companies-api-openapi.yml
  format: yaml
  label: Smarter Data Companies API
  slug: smarterdata-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-companies-api-openapi.yml
- filename: smarterdata-contacts-api-openapi.yml
  format: yaml
  label: Smarter Data Contacts API
  slug: smarterdata-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-contacts-api-openapi.yml
- filename: smarterdata-live-api-openapi.yml
  format: yaml
  label: Smarter Data Live API
  slug: smarterdata-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-live-api-openapi.yml
- filename: smarterdata-size-api-openapi.yml
  format: yaml
  label: Smarter Data Size API
  slug: smarterdata-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-size-api-openapi.yml
- filename: smarterdata-verify-and-crawl-api-openapi.yml
  format: yaml
  label: Smarter Data Verify and crawl API
  slug: smarterdata-verify-and-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-verify-and-crawl-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smarterdata.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 21:02:18 2027 GMT
  host: smarterdata.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:40:04 2027 GMT
  host: api.smarterdata.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Smarter Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smarter Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Smarter Data
provider_slug: smarterdata
slug: smarterdata-domain-security
source_filename: smarterdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smarterdata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:02:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.smarterdata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:40:04 2027 GMT\n  hsts: null\ndomains:\n- domain: smarterdata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarterdata/security/smarterdata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Business
- US
- Local
---
