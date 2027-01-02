---
api_specs:
- filename: ymove-app-account-api-openapi.yml
  format: yaml
  label: Your Move Account API
  slug: ymove-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-account-api-openapi.yml
- filename: ymove-app-exercises-api-openapi.yml
  format: yaml
  label: Your Move Exercises API
  slug: ymove-app-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-exercises-api-openapi.yml
- filename: ymove-app-form-analysis-api-openapi.yml
  format: yaml
  label: Your Move Form Analysis API
  slug: ymove-app-form-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-form-analysis-api-openapi.yml
- filename: ymove-app-meal-plans-api-openapi.yml
  format: yaml
  label: Your Move Meal Plans API
  slug: ymove-app-meal-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-meal-plans-api-openapi.yml
- filename: ymove-app-nutrition-api-openapi.yml
  format: yaml
  label: Your Move Nutrition API
  slug: ymove-app-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-nutrition-api-openapi.yml
- filename: ymove-app-programs-api-openapi.yml
  format: yaml
  label: Your Move Programs API
  slug: ymove-app-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-programs-api-openapi.yml
- filename: ymove-app-recipes-api-openapi.yml
  format: yaml
  label: Your Move Recipes API
  slug: ymove-app-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-recipes-api-openapi.yml
- filename: ymove-app-workouts-api-openapi.yml
  format: yaml
  label: Your Move Workouts API
  slug: ymove-app-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-workouts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: ymove.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 10:07:34 2027 GMT
  host: ymove.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 05:09:35 2027 GMT
  host: docs.ymove.app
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
- cert_expires: Feb 10 08:34:42 2027 GMT
  host: exercise-api.ymove.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Your Move Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Your Move, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Your Move
provider_slug: ymove-app
slug: ymove-app-domain-security
source_filename: ymove-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ymove.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:07:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ymove.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:09:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: exercise-api.ymove.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:34:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ymove.app\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ymove-app/security/ymove-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fitness
- Video
- Nutrition
- White Label
---
