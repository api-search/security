---
api_specs:
- filename: testmo-automation-runs-api-openapi.yml
  format: yaml
  label: Testmo Automation Runs API
  slug: testmo-automation-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-automation-runs-api-openapi.yml
- filename: testmo-automation-sources-api-openapi.yml
  format: yaml
  label: Testmo Automation Sources API
  slug: testmo-automation-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-automation-sources-api-openapi.yml
- filename: testmo-milestones-api-openapi.yml
  format: yaml
  label: Testmo Milestones API
  slug: testmo-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-milestones-api-openapi.yml
- filename: testmo-projects-api-openapi.yml
  format: yaml
  label: Testmo Projects API
  slug: testmo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-projects-api-openapi.yml
- filename: testmo-sessions-api-openapi.yml
  format: yaml
  label: Testmo Sessions API
  slug: testmo-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-sessions-api-openapi.yml
- filename: testmo-test-case-management-api-openapi.yml
  format: yaml
  label: Testmo Test Case Management API
  slug: testmo-test-case-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-test-case-management-api-openapi.yml
- filename: testmo-test-runs-api-openapi.yml
  format: yaml
  label: Testmo Test Runs API
  slug: testmo-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testmo/openapi/testmo-test-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: testmo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
hosts:
- cert_expires: Mar  8 18:07:22 2027 GMT
  host: www.testmo.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  8 18:07:22 2027 GMT
  host: docs.testmo.com
  hsts: true
  hsts_max_age: 259200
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Testmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Testmo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Testmo
provider_slug: testmo
slug: testmo-domain-security
source_filename: testmo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.testmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:07:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.testmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:07:22 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: testmo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/testmo/security/testmo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Test Runs
- Test Management
- Test Automation
- QA
- Exploratory Testing
- CI/CD
- Quality Assurance
- Developer Tools
---
