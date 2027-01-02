---
api_specs:
- filename: wahoo-permissions-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Permissions API
  slug: wahoo-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-permissions-api-openapi.yml
- filename: wahoo-plans-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Plans API
  slug: wahoo-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-plans-api-openapi.yml
- filename: wahoo-power-zones-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Power Zones API
  slug: wahoo-power-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-power-zones-api-openapi.yml
- filename: wahoo-routes-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Routes API
  slug: wahoo-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-routes-api-openapi.yml
- filename: wahoo-users-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Users API
  slug: wahoo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-users-api-openapi.yml
- filename: wahoo-workout-file-uploads-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workout File Uploads API
  slug: wahoo-workout-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workout-file-uploads-api-openapi.yml
- filename: wahoo-workout-summaries-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workout Summaries API
  slug: wahoo-workout-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workout-summaries-api-openapi.yml
- filename: wahoo-workouts-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workouts API
  slug: wahoo-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workouts-api-openapi.yml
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
  domain: wahoofitness.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wahooligan.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.wahoofitness.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: developers.wahooligan.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 03:23:49 2027 GMT
  host: cloud-api.wahooligan.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wahoo Fitness Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wahoo Fitness, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wahoo Fitness
provider_slug: wahoo
slug: wahoo-domain-security
source_filename: wahoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wahoofitness.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.wahooligan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: cloud-api.wahooligan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 03:23:49 2027 GMT\n  hsts: false\ndomains:\n- domain: wahoofitness.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wahooligan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wahoo/security/wahoo-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Fitness
- Cycling
- Endurance Training
- Bike Computers
- Smart Trainers
- Indoor Cycling
- Heart Rate
- Power Meters
- GPS
- Wearables
- Hardware
- FIT Files
- Webhook
- OAuth
- Authentication
---
