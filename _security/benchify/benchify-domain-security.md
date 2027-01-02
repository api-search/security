---
api_specs:
- filename: benchify-contracts-api-openapi.yml
  format: yaml
  label: Benchify Contracts API
  slug: benchify-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-contracts-api-openapi.yml
- filename: benchify-health-api-openapi.yml
  format: yaml
  label: Benchify Health API
  slug: benchify-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-health-api-openapi.yml
- filename: benchify-optimization-api-openapi.yml
  format: yaml
  label: Benchify Optimization API
  slug: benchify-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-optimization-api-openapi.yml
- filename: benchify-redlines-api-openapi.yml
  format: yaml
  label: Benchify Redlines API
  slug: benchify-redlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-redlines-api-openapi.yml
- filename: benchify-test-data-api-openapi.yml
  format: yaml
  label: Benchify Test Data API
  slug: benchify-test-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-test-data-api-openapi.yml
- filename: benchify-users-api-openapi.yml
  format: yaml
  label: Benchify Users API
  slug: benchify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchify/openapi/benchify-users-api-openapi.yml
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
  domain: benchify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 25 16:46:00 2027 GMT
  host: www.benchify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 10:31:58 2027 GMT
  host: docs.benchify.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Benchify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Benchify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Benchify
provider_slug: benchify
slug: benchify-domain-security
source_filename: benchify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.benchify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:46:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.benchify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:31:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: benchify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/benchify/security/benchify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Benefits
- Contract Management
- Software-as-a-Service
---
