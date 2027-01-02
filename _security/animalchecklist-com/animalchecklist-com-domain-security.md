---
api_specs:
- filename: animalchecklist-com-account-api-openapi.yml
  format: yaml
  label: animalchecklist-com Account API
  slug: animalchecklist-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-account-api-openapi.yml
- filename: animalchecklist-com-catalogue-api-openapi.yml
  format: yaml
  label: animalchecklist-com Catalogue API
  slug: animalchecklist-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-catalogue-api-openapi.yml
- filename: animalchecklist-com-diagnostics-api-openapi.yml
  format: yaml
  label: animalchecklist-com Diagnostics API
  slug: animalchecklist-com-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-diagnostics-api-openapi.yml
- filename: animalchecklist-com-leaderboard-api-openapi.yml
  format: yaml
  label: animalchecklist-com Leaderboard API
  slug: animalchecklist-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-leaderboard-api-openapi.yml
- filename: animalchecklist-com-quiz-api-openapi.yml
  format: yaml
  label: animalchecklist-com Quiz API
  slug: animalchecklist-com-quiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-quiz-api-openapi.yml
- filename: animalchecklist-com-recognition-api-openapi.yml
  format: yaml
  label: animalchecklist-com Recognition API
  slug: animalchecklist-com-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-recognition-api-openapi.yml
- filename: animalchecklist-com-sightings-api-openapi.yml
  format: yaml
  label: animalchecklist-com Sightings API
  slug: animalchecklist-com-sightings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalchecklist-com/openapi/animalchecklist-com-sightings-api-openapi.yml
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
  domain: animalchecklist.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 19:56:39 2027 GMT
  host: animalchecklist.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: animalchecklist-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for animalchecklist-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: animalchecklist-com
provider_slug: animalchecklist-com
slug: animalchecklist-com-domain-security
source_filename: animalchecklist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: animalchecklist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:56:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: animalchecklist.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/animalchecklist-com/security/animalchecklist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Animals
- Checklist
- Mobile App
- Free
---
