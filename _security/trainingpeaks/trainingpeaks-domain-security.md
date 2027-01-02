---
api_specs:
- filename: trainingpeaks-athlete-api-openapi.yml
  format: yaml
  label: TrainingPeaks Athlete API
  slug: trainingpeaks-athlete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-athlete-api-openapi.yml
- filename: trainingpeaks-coach-api-openapi.yml
  format: yaml
  label: TrainingPeaks Coach API
  slug: trainingpeaks-coach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-coach-api-openapi.yml
- filename: trainingpeaks-events-api-openapi.yml
  format: yaml
  label: TrainingPeaks Events API
  slug: trainingpeaks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-events-api-openapi.yml
- filename: trainingpeaks-file-api-openapi.yml
  format: yaml
  label: TrainingPeaks File API
  slug: trainingpeaks-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-file-api-openapi.yml
- filename: trainingpeaks-info-api-openapi.yml
  format: yaml
  label: TrainingPeaks Info API
  slug: trainingpeaks-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-info-api-openapi.yml
- filename: trainingpeaks-metrics-api-openapi.yml
  format: yaml
  label: TrainingPeaks Metrics API
  slug: trainingpeaks-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-metrics-api-openapi.yml
- filename: trainingpeaks-nutrition-api-openapi.yml
  format: yaml
  label: TrainingPeaks Nutrition API
  slug: trainingpeaks-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-nutrition-api-openapi.yml
- filename: trainingpeaks-routes-api-openapi.yml
  format: yaml
  label: TrainingPeaks Routes API
  slug: trainingpeaks-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-routes-api-openapi.yml
- filename: trainingpeaks-webhooks-api-openapi.yml
  format: yaml
  label: TrainingPeaks Webhooks API
  slug: trainingpeaks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-webhooks-api-openapi.yml
- filename: trainingpeaks-workouts-api-openapi.yml
  format: yaml
  label: TrainingPeaks Workouts API
  slug: trainingpeaks-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainingpeaks/openapi/trainingpeaks-workouts-api-openapi.yml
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
  domain: trainingpeaks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.trainingpeaks.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 02:07:39 2027 GMT
  host: api.trainingpeaks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.sandbox.trainingpeaks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TrainingPeaks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrainingPeaks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TrainingPeaks
provider_slug: trainingpeaks
slug: trainingpeaks-domain-security
source_filename: trainingpeaks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trainingpeaks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.trainingpeaks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 02:07:39 2027 GMT\n  hsts: null\n- host: api.sandbox.trainingpeaks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: trainingpeaks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n"
source_yaml_url: https://artifacts.apis.io/trainingpeaks/security/trainingpeaks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Endurance Training
- Workouts
- Coaching
- Sports
- Health
- Wearables
---
