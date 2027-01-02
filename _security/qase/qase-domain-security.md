---
api_specs:
- filename: qase-cases-api-openapi.yml
  format: yaml
  label: Qase Cases API
  slug: qase-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-cases-api-openapi.yml
- filename: qase-defects-api-openapi.yml
  format: yaml
  label: Qase Defects API
  slug: qase-defects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-defects-api-openapi.yml
- filename: qase-plans-api-openapi.yml
  format: yaml
  label: Qase Plans API
  slug: qase-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-plans-api-openapi.yml
- filename: qase-projects-api-openapi.yml
  format: yaml
  label: Qase Projects API
  slug: qase-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-projects-api-openapi.yml
- filename: qase-results-api-openapi.yml
  format: yaml
  label: Qase Results API
  slug: qase-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-results-api-openapi.yml
- filename: qase-runs-api-openapi.yml
  format: yaml
  label: Qase Runs API
  slug: qase-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-runs-api-openapi.yml
- filename: qase-suites-api-openapi.yml
  format: yaml
  label: Qase Suites API
  slug: qase-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qase/openapi/qase-suites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@qase.io"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qase.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  1 13:38:55 2027 GMT
  host: qase.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 08:46:28 2027 GMT
  host: developers.qase.io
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
- cert_expires: Apr  3 11:29:54 2027 GMT
  host: api.qase.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qase
provider_slug: qase
slug: qase-domain-security
source_filename: qase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:38:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.qase.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.qase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 11:29:54 2027 GMT\n  hsts: null\ndomains:\n- domain: qase.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@qase.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\
  \n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qase/security/qase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Test Runs
- Test Management
- Test Cases
- QA
- Testing
- Test Ops
- Test Results
- Defects
- Quality Assurance
- Test Automation
---
