---
api_specs:
- filename: apivault-all-api-openapi.yml
  format: yaml
  label: Apivault All API
  slug: apivault-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-all-api-openapi.yml
- filename: apivault-auth-api-openapi.yml
  format: yaml
  label: Apivault Auth API
  slug: apivault-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-auth-api-openapi.yml
- filename: apivault-categories-api-openapi.yml
  format: yaml
  label: Apivault Categories API
  slug: apivault-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-categories-api-openapi.yml
- filename: apivault-category-api-openapi.yml
  format: yaml
  label: Apivault Category API
  slug: apivault-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-category-api-openapi.yml
- filename: apivault-count-api-openapi.yml
  format: yaml
  label: Apivault Count API
  slug: apivault-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-count-api-openapi.yml
- filename: apivault-create-api-openapi.yml
  format: yaml
  label: Apivault Create API
  slug: apivault-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-create-api-openapi.yml
- filename: apivault-detail-api-openapi.yml
  format: yaml
  label: Apivault Detail API
  slug: apivault-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-detail-api-openapi.yml
- filename: apivault-interaction-api-openapi.yml
  format: yaml
  label: Apivault Interaction API
  slug: apivault-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-interaction-api-openapi.yml
- filename: apivault-my-api-api-openapi.yml
  format: yaml
  label: Apivault My API
  slug: apivault-my-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-my-api-api-openapi.yml
- filename: apivault-pending-api-openapi.yml
  format: yaml
  label: Apivault Pending API
  slug: apivault-pending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-pending-api-openapi.yml
- filename: apivault-random-api-openapi.yml
  format: yaml
  label: Apivault Random API
  slug: apivault-random-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-random-api-openapi.yml
- filename: apivault-search-api-openapi.yml
  format: yaml
  label: Apivault Search API
  slug: apivault-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apivault/openapi/apivault-search-api-openapi.yml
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
  domain: apivault.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 18:19:23 2027 GMT
  host: apivault.dev
  hsts: false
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
- cert_expires: Feb  4 18:19:23 2027 GMT
  host: api.apivault.dev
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
name: Apivault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apivault, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Apivault
provider_slug: apivault
slug: apivault-domain-security
source_filename: apivault-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apivault.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:19:23 2027 GMT\n  hsts: false\n- host: api.apivault.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:19:23 2027 GMT\n  hsts: null\ndomains:\n- domain: apivault.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apivault/security/apivault-domain-security.yml
summary_line: TLSv1.3
tags:
- API Catalog
- API Directory
- API Discovery
- Open Source
- Public APIs
---
