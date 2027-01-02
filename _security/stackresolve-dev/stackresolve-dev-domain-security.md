---
api_specs:
- filename: stackresolve-dev-account-api-openapi.yml
  format: yaml
  label: stackresolve-dev Account API
  slug: stackresolve-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-account-api-openapi.yml
- filename: stackresolve-dev-audit-api-openapi.yml
  format: yaml
  label: stackresolve-dev Audit API
  slug: stackresolve-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-audit-api-openapi.yml
- filename: stackresolve-dev-company-api-openapi.yml
  format: yaml
  label: stackresolve-dev Company API
  slug: stackresolve-dev-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-company-api-openapi.yml
- filename: stackresolve-dev-compare-api-openapi.yml
  format: yaml
  label: stackresolve-dev Compare API
  slug: stackresolve-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-compare-api-openapi.yml
- filename: stackresolve-dev-competitors-api-openapi.yml
  format: yaml
  label: stackresolve-dev Competitors API
  slug: stackresolve-dev-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-competitors-api-openapi.yml
- filename: stackresolve-dev-find-tools-api-openapi.yml
  format: yaml
  label: stackresolve-dev Find Tools API
  slug: stackresolve-dev-find-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-find-tools-api-openapi.yml
- filename: stackresolve-dev-plans-api-openapi.yml
  format: yaml
  label: stackresolve-dev Plans API
  slug: stackresolve-dev-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-plans-api-openapi.yml
- filename: stackresolve-dev-pricing-api-openapi.yml
  format: yaml
  label: stackresolve-dev Pricing API
  slug: stackresolve-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-pricing-api-openapi.yml
- filename: stackresolve-dev-profile-api-openapi.yml
  format: yaml
  label: stackresolve-dev Profile API
  slug: stackresolve-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-profile-api-openapi.yml
- filename: stackresolve-dev-registry-api-openapi.yml
  format: yaml
  label: stackresolve-dev Registry API
  slug: stackresolve-dev-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-registry-api-openapi.yml
- filename: stackresolve-dev-research-api-openapi.yml
  format: yaml
  label: stackresolve-dev Research API
  slug: stackresolve-dev-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-research-api-openapi.yml
- filename: stackresolve-dev-search-api-openapi.yml
  format: yaml
  label: stackresolve-dev Search API
  slug: stackresolve-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackresolve-dev/openapi/stackresolve-dev-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stackresolve.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:47:47 2027 GMT
  host: stackresolve.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May  7 23:59:59 2027 GMT
  host: api.stackresolve.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: stackresolve-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stackresolve-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: stackresolve-dev
provider_slug: stackresolve-dev
slug: stackresolve-dev-domain-security
source_filename: stackresolve-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackresolve.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:47:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stackresolve.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stackresolve.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackresolve-dev/security/stackresolve-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- Software Registry
- Web Intelligence
- API Platform
- Developer Tools
---
