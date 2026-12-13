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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: proxymail.qa
  spf: true
hosts:
- cert_expires: Jan  9 17:21:21 2027 GMT
  host: proxymail.qa
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proxy Mail QA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxy Mail QA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Proxy Mail QA
provider_slug: proxymail-qa
slug: proxymail-qa-domain-security
source_filename: proxymail-qa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxymail.qa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 17:21:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proxymail.qa\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxymail-qa/security/proxymail-qa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Testing
- QA
- Disposable
---
