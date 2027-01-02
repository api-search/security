---
api_specs:
- filename: testim-io-branches-api-openapi.yml
  format: yaml
  label: Testim Io Branches API
  slug: testim-io-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-branches-api-openapi.yml
- filename: testim-io-executions-api-openapi.yml
  format: yaml
  label: Testim Io Executions API
  slug: testim-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-executions-api-openapi.yml
- filename: testim-io-labels-api-openapi.yml
  format: yaml
  label: Testim Io Labels API
  slug: testim-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-labels-api-openapi.yml
- filename: testim-io-mobile-applications-api-openapi.yml
  format: yaml
  label: Testim Io Mobile Applications API
  slug: testim-io-mobile-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-mobile-applications-api-openapi.yml
- filename: testim-io-suites-api-openapi.yml
  format: yaml
  label: Testim Io Suites API
  slug: testim-io-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-suites-api-openapi.yml
- filename: testim-io-test-plans-api-openapi.yml
  format: yaml
  label: Testim Io Test plans API
  slug: testim-io-test-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-test-plans-api-openapi.yml
- filename: testim-io-tests-api-openapi.yml
  format: yaml
  label: Testim Io Tests API
  slug: testim-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testim-io/openapi/testim-io-tests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - '0 issuewild "text box: sectigo.com"'
  - '0 iodef "mailto: alerts@testim.io"'
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: testim.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - globalsign
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tricentis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - postman
  - slack
hosts:
- cert_expires: Mar 10 04:50:14 2027 GMT
  host: www.testim.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: docs.tricentis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:50:30 2027 GMT
  host: api.testim.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Testim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Testim, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Testim
provider_slug: testim-io
slug: testim-io-domain-security
source_filename: testim-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.testim.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:50:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tricentis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.testim.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:50:30 2027 GMT\n  hsts: null\ndomains:\n- domain: testim.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - '0 issuewild \"text box: sectigo.com\"'\n  - '0 iodef \"mailto: alerts@testim.io\"'\n  - 0 issue \"amazon.com\"\n\
  \  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - globalsign\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tricentis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - postman\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/testim-io/security/testim-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Testing
- Test Automation
- Quality Assurance
- CI/CD
- Mobile Testing
- Software Testing
- DevOps
- Company
- Developer Tools
- Testing
- QA
- AI Testing
- End-to-End Testing
---
