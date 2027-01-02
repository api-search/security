---
api_specs:
- filename: hevy-exercisehistory-api-openapi.yml
  format: yaml
  label: Hevy Exercise History API
  slug: hevy-exercisehistory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-exercisehistory-api-openapi.yml
- filename: hevy-exercisetemplates-api-openapi.yml
  format: yaml
  label: Hevy Exercise Templates API
  slug: hevy-exercisetemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-exercisetemplates-api-openapi.yml
- filename: hevy-measurements-api-openapi.yml
  format: yaml
  label: Hevy Measurements API
  slug: hevy-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-measurements-api-openapi.yml
- filename: hevy-routinefolders-api-openapi.yml
  format: yaml
  label: Hevy Routine Folders API
  slug: hevy-routinefolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-routinefolders-api-openapi.yml
- filename: hevy-routines-api-openapi.yml
  format: yaml
  label: Hevy Routines API
  slug: hevy-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-routines-api-openapi.yml
- filename: hevy-users-api-openapi.yml
  format: yaml
  label: Hevy Users API
  slug: hevy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-users-api-openapi.yml
- filename: hevy-workouts-api-openapi.yml
  format: yaml
  label: Hevy Workouts API
  slug: hevy-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevy/openapi/hevy-workouts-api-openapi.yml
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
  domain: hevyapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hevy.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Feb 19 17:51:12 2027 GMT
  host: www.hevyapp.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 02:25:29 2027 GMT
  host: api.hevyapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 04:26:39 2027 GMT
  host: hevy.com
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
name: Hevy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hevy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hevy
provider_slug: hevy
slug: hevy-domain-security
source_filename: hevy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hevyapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:51:12 2027 GMT\n  hsts: false\n- host: api.hevyapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 02:25:29 2027 GMT\n  hsts: false\n- host: hevy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:26:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hevyapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: hevy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - openai\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hevy/security/hevy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fitness
- Health
- Workout Tracking
- Strength Training
- Consumer App
- Mobile
- Quantified Self
- Personal Training
- Health Data
---
