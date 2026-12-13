---
api_specs:
- filename: apigit-mocks-api-openapi.yml
  format: yaml
  label: APIGit Mocks API
  slug: apigit-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-mocks-api-openapi.yml
- filename: apigit-repositories-api-openapi.yml
  format: yaml
  label: APIGit Repositories API
  slug: apigit-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-repositories-api-openapi.yml
- filename: apigit-apis-api-openapi.yml
  format: yaml
  label: APIGit APIs API
  slug: apigit-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-apis-api-openapi.yml
- filename: apigit-tests-api-openapi.yml
  format: yaml
  label: APIGit Tests API
  slug: apigit-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-tests-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: apigit.com
  spf: true
hosts:
- cert_expires: Jan  7 05:46:21 2027 GMT
  host: apigit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: app.apigit.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: APIGit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIGit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: APIGit
provider_slug: apigit
slug: apigit-domain-security
source_filename: apigit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apigit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 05:46:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.apigit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: apigit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apigit/security/apigit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Design
- API Lifecycle
- Developer Tools
- Documentation
- Version Control
- Governance
- Mocking
- Platform
---
