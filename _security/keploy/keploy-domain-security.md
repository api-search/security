---
api_specs:
- filename: keploy-api-keys-api-openapi.yml
  format: yaml
  label: Keploy API Keys API
  slug: keploy-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-api-keys-api-openapi.yml
- filename: keploy-apps-api-openapi.yml
  format: yaml
  label: Keploy Apps API
  slug: keploy-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-apps-api-openapi.yml
- filename: keploy-branches-api-openapi.yml
  format: yaml
  label: Keploy Branches API
  slug: keploy-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-branches-api-openapi.yml
- filename: keploy-clusters-api-openapi.yml
  format: yaml
  label: Keploy Clusters API
  slug: keploy-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-clusters-api-openapi.yml
- filename: keploy-company-api-openapi.yml
  format: yaml
  label: Keploy Company API
  slug: keploy-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-company-api-openapi.yml
- filename: keploy-generation-history-api-openapi.yml
  format: yaml
  label: Keploy Generation History API
  slug: keploy-generation-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-generation-history-api-openapi.yml
- filename: keploy-jobs-api-openapi.yml
  format: yaml
  label: Keploy Jobs API
  slug: keploy-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-jobs-api-openapi.yml
- filename: keploy-load-tests-api-openapi.yml
  format: yaml
  label: Keploy Load Tests API
  slug: keploy-load-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-load-tests-api-openapi.yml
- filename: keploy-recordings-api-openapi.yml
  format: yaml
  label: Keploy Recordings API
  slug: keploy-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-recordings-api-openapi.yml
- filename: keploy-smartset-api-openapi.yml
  format: yaml
  label: Keploy Smart Set API
  slug: keploy-smartset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-smartset-api-openapi.yml
- filename: keploy-test-reports-api-openapi.yml
  format: yaml
  label: Keploy Test Reports API
  slug: keploy-test-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-test-reports-api-openapi.yml
- filename: keploy-test-runs-api-openapi.yml
  format: yaml
  label: Keploy Test Runs API
  slug: keploy-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-test-runs-api-openapi.yml
- filename: keploy-test-suites-api-openapi.yml
  format: yaml
  label: Keploy Test Suites API
  slug: keploy-test-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-test-suites-api-openapi.yml
- filename: keploy-users-api-openapi.yml
  format: yaml
  label: Keploy Users API
  slug: keploy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keploy/openapi/keploy-users-api-openapi.yml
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
  domain: keploy.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.keploy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: keploy.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:18:27 2027 GMT
  host: api.keploy.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Keploy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keploy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Keploy
provider_slug: keploy
slug: keploy-domain-security
source_filename: keploy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keploy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: keploy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.keploy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:18:27 2027 GMT\n  hsts: null\ndomains:\n- domain: keploy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keploy/security/keploy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Testing & QA
- API Testing
- Integration/Regression Testing
- Unit Test Generation
- Contract Testing
- CI/CD
- Developer Tools
- AI / Agent Tooling
- eBPF / Observability
- Test Data & Mocking
- Testing
---
