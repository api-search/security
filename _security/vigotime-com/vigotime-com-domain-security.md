---
api_specs:
- filename: vigotime-com-account-api-openapi.yml
  format: yaml
  label: vigotime-com Account API
  slug: vigotime-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigotime-com/openapi/vigotime-com-account-api-openapi.yml
- filename: vigotime-com-api-tokens-api-openapi.yml
  format: yaml
  label: vigotime-com API Tokens API
  slug: vigotime-com-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigotime-com/openapi/vigotime-com-api-tokens-api-openapi.yml
- filename: vigotime-com-health-api-openapi.yml
  format: yaml
  label: vigotime-com Health API
  slug: vigotime-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigotime-com/openapi/vigotime-com-health-api-openapi.yml
- filename: vigotime-com-signup-api-openapi.yml
  format: yaml
  label: vigotime-com Signup API
  slug: vigotime-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigotime-com/openapi/vigotime-com-signup-api-openapi.yml
- filename: vigotime-com-stateless-solve-api-openapi.yml
  format: yaml
  label: vigotime-com Stateless Solve API
  slug: vigotime-com-stateless-solve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigotime-com/openapi/vigotime-com-stateless-solve-api-openapi.yml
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
  domain: vigotime.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 13:10:56 2027 GMT
  host: vigotime.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 13:10:42 2027 GMT
  host: developer.vigotime.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 13:11:08 2027 GMT
  host: api.vigotime.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: vigotime-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vigotime-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: vigotime-com
provider_slug: vigotime-com
slug: vigotime-com-domain-security
source_filename: vigotime-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vigotime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:10:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.vigotime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:10:42 2027 GMT\n  hsts: false\n- host: api.vigotime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:11:08 2027 GMT\n  hsts: null\ndomains:\n- domain: vigotime.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vigotime-com/security/vigotime-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Scheduling
- Time Tracking
- Workforce Management
- Automation
---
