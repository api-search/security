---
api_specs:
- filename: codeclimate-issues-api-openapi.yml
  format: yaml
  label: Code Climate Issues API
  slug: codeclimate-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-issues-api-openapi.yml
- filename: codeclimate-organizations-api-openapi.yml
  format: yaml
  label: Code Climate Organizations API
  slug: codeclimate-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-organizations-api-openapi.yml
- filename: codeclimate-repositories-api-openapi.yml
  format: yaml
  label: Code Climate Repositories API
  slug: codeclimate-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-repositories-api-openapi.yml
- filename: codeclimate-services-api-openapi.yml
  format: yaml
  label: Code Climate Services API
  slug: codeclimate-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-services-api-openapi.yml
- filename: codeclimate-snapshots-api-openapi.yml
  format: yaml
  label: Code Climate Snapshots API
  slug: codeclimate-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-snapshots-api-openapi.yml
- filename: codeclimate-test-coverage-api-openapi.yml
  format: yaml
  label: Code Climate Test Coverage API
  slug: codeclimate-test-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeclimate/openapi/codeclimate-test-coverage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codeclimate.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - notion
hosts:
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: codeclimate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: developer.codeclimate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: api.codeclimate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Code Climate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Code Climate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Code Climate
provider_slug: codeclimate
slug: codeclimate-domain-security
source_filename: codeclimate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codeclimate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.codeclimate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.codeclimate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: codeclimate.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - notion\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codeclimate/security/codeclimate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Quality
- Static Analysis
- Test Coverage
- Engineering Analytics
- DevOps
- Developer Tools
---
