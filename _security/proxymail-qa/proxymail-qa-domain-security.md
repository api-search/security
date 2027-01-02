---
api_specs:
- filename: proxymail-qa-addresses-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Addresses API
  slug: proxymail-qa-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-addresses-api-openapi.yml
- filename: proxymail-qa-cleanup-list-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Cleanup List API
  slug: proxymail-qa-cleanup-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-cleanup-list-api-openapi.yml
- filename: proxymail-qa-flow-checks-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Flow Checks API
  slug: proxymail-qa-flow-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-flow-checks-api-openapi.yml
- filename: proxymail-qa-form-sections-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Form Sections API
  slug: proxymail-qa-form-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-form-sections-api-openapi.yml
- filename: proxymail-qa-form-values-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Form Values API
  slug: proxymail-qa-form-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-form-values-api-openapi.yml
- filename: proxymail-qa-project-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Project API
  slug: proxymail-qa-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-project-api-openapi.yml
- filename: proxymail-qa-runs-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Runs API
  slug: proxymail-qa-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-runs-api-openapi.yml
- filename: proxymail-qa-signup-starters-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Signup Starters API
  slug: proxymail-qa-signup-starters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-signup-starters-api-openapi.yml
- filename: proxymail-qa-variants-api-openapi.yml
  format: yaml
  label: Proxy Mail QA Variants API
  slug: proxymail-qa-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymail-qa/openapi/proxymail-qa-variants-api-openapi.yml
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
  domain: proxymail.qa
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:45:33 2027 GMT
  host: proxymail.qa
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 17:14:41 2027 GMT
  host: api.proxymail.qa
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Proxy Mail QA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxy Mail QA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Proxy Mail QA
provider_slug: proxymail-qa
slug: proxymail-qa-domain-security
source_filename: proxymail-qa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxymail.qa\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:45:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.proxymail.qa\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:14:41 2027 GMT\n  hsts: null\ndomains:\n- domain: proxymail.qa\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxymail-qa/security/proxymail-qa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Testing
- QA
- Disposable
---
