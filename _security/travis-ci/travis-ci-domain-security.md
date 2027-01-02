---
api_specs:
- filename: travis-ci-builds-api-openapi.yml
  format: yaml
  label: Travis CI Builds API
  slug: travis-ci-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-builds-api-openapi.yml
- filename: travis-ci-jobs-api-openapi.yml
  format: yaml
  label: Travis CI Jobs API
  slug: travis-ci-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-jobs-api-openapi.yml
- filename: travis-ci-logs-api-openapi.yml
  format: yaml
  label: Travis CI Logs API
  slug: travis-ci-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-logs-api-openapi.yml
- filename: travis-ci-organizations-api-openapi.yml
  format: yaml
  label: Travis CI Organizations API
  slug: travis-ci-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-organizations-api-openapi.yml
- filename: travis-ci-repositories-api-openapi.yml
  format: yaml
  label: Travis CI Repositories API
  slug: travis-ci-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-repositories-api-openapi.yml
- filename: travis-ci-users-api-openapi.yml
  format: yaml
  label: Travis CI Users API
  slug: travis-ci-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travis-ci/openapi/travis-ci-users-api-openapi.yml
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
  domain: travis-ci.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 21:39:16 2027 GMT
  host: www.travis-ci.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: developer.travis-ci.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.travis-ci.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Travis CI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Travis CI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Travis CI
provider_slug: travis-ci
slug: travis-ci-domain-security
source_filename: travis-ci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.travis-ci.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:39:16 2027 GMT\n  hsts: false\n- host: developer.travis-ci.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.travis-ci.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: travis-ci.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travis-ci/security/travis-ci-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DevOps
- CI/CD
- Builds
- Open Source
- Hosted
- GitHub
---
