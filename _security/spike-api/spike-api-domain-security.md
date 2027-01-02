---
api_specs:
- filename: spike-api-auth-api-openapi.yml
  format: yaml
  label: Spike Auth API
  slug: spike-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-auth-api-openapi.yml
- filename: spike-api-lab-reports-api-openapi.yml
  format: yaml
  label: Spike Lab Reports API
  slug: spike-api-lab-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-lab-reports-api-openapi.yml
- filename: spike-api-nutrition-ai-api-openapi.yml
  format: yaml
  label: Spike Nutrition AI API
  slug: spike-api-nutrition-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-nutrition-ai-api-openapi.yml
- filename: spike-api-provider-integrations-api-openapi.yml
  format: yaml
  label: Spike Provider Integrations API
  slug: spike-api-provider-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-provider-integrations-api-openapi.yml
- filename: spike-api-provider-records-api-openapi.yml
  format: yaml
  label: Spike Provider Records API
  slug: spike-api-provider-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-provider-records-api-openapi.yml
- filename: spike-api-sdk-push-api-openapi.yml
  format: yaml
  label: Spike SDK Push API
  slug: spike-api-sdk-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-sdk-push-api-openapi.yml
- filename: spike-api-sleep-api-openapi.yml
  format: yaml
  label: Spike Sleep API
  slug: spike-api-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-sleep-api-openapi.yml
- filename: spike-api-statistics-api-openapi.yml
  format: yaml
  label: Spike Statistics API
  slug: spike-api-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-statistics-api-openapi.yml
- filename: spike-api-time-series-api-openapi.yml
  format: yaml
  label: Spike Time Series API
  slug: spike-api-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-time-series-api-openapi.yml
- filename: spike-api-users-api-openapi.yml
  format: yaml
  label: Spike Users API
  slug: spike-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-users-api-openapi.yml
- filename: spike-api-workouts-api-openapi.yml
  format: yaml
  label: Spike Workouts API
  slug: spike-api-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-api/openapi/spike-api-workouts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spikeapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 07:46:58 2027 GMT
  host: www.spikeapi.com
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
- cert_expires: Feb  4 08:31:24 2027 GMT
  host: docs.spikeapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 31 00:47:40 2027 GMT
  host: app-api.spikeapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spike Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spike, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spike
provider_slug: spike-api
slug: spike-api-domain-security
source_filename: spike-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spikeapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:46:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.spikeapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:31:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app-api.spikeapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 00:47:40 2027 GMT\n  hsts: null\ndomains:\n- domain: spikeapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spike-api/security/spike-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health Data
- Wearables
- Fitness
- Digital Health
- Data Aggregation
- HIPAA
---
