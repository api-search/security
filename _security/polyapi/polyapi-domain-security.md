---
api_specs:
- filename: polyapi-api-functions-api-openapi.yml
  format: yaml
  label: PolyAPI API Functions API
  slug: polyapi-api-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-api-functions-api-openapi.yml
- filename: polyapi-assistants-api-openapi.yml
  format: yaml
  label: PolyAPI Assistants API
  slug: polyapi-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-assistants-api-openapi.yml
- filename: polyapi-client-functions-api-openapi.yml
  format: yaml
  label: PolyAPI Client Functions API
  slug: polyapi-client-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-client-functions-api-openapi.yml
- filename: polyapi-environments-api-openapi.yml
  format: yaml
  label: PolyAPI Environments API
  slug: polyapi-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-environments-api-openapi.yml
- filename: polyapi-jobs-api-openapi.yml
  format: yaml
  label: PolyAPI Jobs API
  slug: polyapi-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-jobs-api-openapi.yml
- filename: polyapi-schemas-api-openapi.yml
  format: yaml
  label: PolyAPI Schemas API
  slug: polyapi-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-schemas-api-openapi.yml
- filename: polyapi-server-functions-api-openapi.yml
  format: yaml
  label: PolyAPI Server Functions API
  slug: polyapi-server-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-server-functions-api-openapi.yml
- filename: polyapi-triggers-api-openapi.yml
  format: yaml
  label: PolyAPI Triggers API
  slug: polyapi-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-triggers-api-openapi.yml
- filename: polyapi-variables-api-openapi.yml
  format: yaml
  label: PolyAPI Variables API
  slug: polyapi-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-variables-api-openapi.yml
- filename: polyapi-webhooks-api-openapi.yml
  format: yaml
  label: PolyAPI Webhooks API
  slug: polyapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyapi/openapi/polyapi-webhooks-api-openapi.yml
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
  domain: polyapi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 25 00:58:04 2027 GMT
  host: polyapi.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 00:39:57 2027 GMT
  host: na1.polyapi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 03:52:40 2027 GMT
  host: eu1.polyapi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PolyAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PolyAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PolyAPI
provider_slug: polyapi
slug: polyapi-domain-security
source_filename: polyapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polyapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:58:04 2027 GMT\n  hsts: false\n- host: na1.polyapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:39:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eu1.polyapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:52:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polyapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polyapi/security/polyapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Integration
- Microservices
- Middleware
- Orchestration
- Pro-Code-API-Composition
---
