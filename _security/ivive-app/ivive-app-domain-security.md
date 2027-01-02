---
api_specs:
- filename: ivive-app-auth-api-openapi.yml
  format: yaml
  label: ivive.app Auth API
  slug: ivive-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-auth-api-openapi.yml
- filename: ivive-app-correction-equations-api-openapi.yml
  format: yaml
  label: ivive.app Correction Equations API
  slug: ivive-app-correction-equations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-correction-equations-api-openapi.yml
- filename: ivive-app-health-api-openapi.yml
  format: yaml
  label: ivive.app Health API
  slug: ivive-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-health-api-openapi.yml
- filename: ivive-app-ivivc-api-openapi.yml
  format: yaml
  label: ivive.app Ivivc API
  slug: ivive-app-ivivc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-ivivc-api-openapi.yml
- filename: ivive-app-ivive-api-openapi.yml
  format: yaml
  label: ivive.app Ivive API
  slug: ivive-app-ivive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-ivive-api-openapi.yml
- filename: ivive-app-library-api-openapi.yml
  format: yaml
  label: ivive.app Library API
  slug: ivive-app-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-library-api-openapi.yml
- filename: ivive-app-molecule-api-openapi.yml
  format: yaml
  label: ivive.app Molecule API
  slug: ivive-app-molecule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-molecule-api-openapi.yml
- filename: ivive-app-pk-api-openapi.yml
  format: yaml
  label: ivive.app Pk API
  slug: ivive-app-pk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-pk-api-openapi.yml
- filename: ivive-app-prediction-api-openapi.yml
  format: yaml
  label: ivive.app Prediction API
  slug: ivive-app-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-prediction-api-openapi.yml
- filename: ivive-app-reference-compounds-api-openapi.yml
  format: yaml
  label: ivive.app Reference Compounds API
  slug: ivive-app-reference-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-reference-compounds-api-openapi.yml
- filename: ivive-app-scaling-api-openapi.yml
  format: yaml
  label: ivive.app Scaling API
  slug: ivive-app-scaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-scaling-api-openapi.yml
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
  domain: ivive.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 14:24:56 2027 GMT
  host: ivive.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 11:14:56 2027 GMT
  host: api.ivive.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ivive.app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ivive.app, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ivive.app
provider_slug: ivive-app
slug: ivive-app-domain-security
source_filename: ivive-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ivive.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:24:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ivive.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 11:14:56 2027 GMT\n  hsts: null\ndomains:\n- domain: ivive.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ivive-app/security/ivive-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- IVIVE
- Drug Discovery
- Hepatic Clearance
- Open Source
---
