---
api_specs:
- filename: aedifion-mqtt-asyncapi.yml
  format: yaml
  label: aedifion MQTT API
  slug: aedifion-mqtt-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aedifion/asyncapi/aedifion-mqtt-asyncapi.yml
- filename: aedifion-ai-api-openapi.yml
  format: yaml
  label: Aedifion AI API
  slug: aedifion-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-ai-api-openapi.yml
- filename: aedifion-alert-api-openapi.yml
  format: yaml
  label: Aedifion Alert API
  slug: aedifion-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-alert-api-openapi.yml
- filename: aedifion-analytics-api-openapi.yml
  format: yaml
  label: Aedifion Analytics API
  slug: aedifion-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-analytics-api-openapi.yml
- filename: aedifion-company-api-openapi.yml
  format: yaml
  label: Aedifion Company API
  slug: aedifion-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-company-api-openapi.yml
- filename: aedifion-component-api-openapi.yml
  format: yaml
  label: Aedifion Component API
  slug: aedifion-component-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-component-api-openapi.yml
- filename: aedifion-controls-api-openapi.yml
  format: yaml
  label: Aedifion Controls API
  slug: aedifion-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-controls-api-openapi.yml
- filename: aedifion-datapoint-api-openapi.yml
  format: yaml
  label: Aedifion Datapoint API
  slug: aedifion-datapoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-datapoint-api-openapi.yml
- filename: aedifion-meta-api-openapi.yml
  format: yaml
  label: Aedifion Meta API
  slug: aedifion-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-meta-api-openapi.yml
- filename: aedifion-project-api-openapi.yml
  format: yaml
  label: Aedifion Project API
  slug: aedifion-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-project-api-openapi.yml
- filename: aedifion-realm-api-openapi.yml
  format: yaml
  label: Aedifion Realm API
  slug: aedifion-realm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-realm-api-openapi.yml
- filename: aedifion-task-api-openapi.yml
  format: yaml
  label: Aedifion Task API
  slug: aedifion-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-task-api-openapi.yml
- filename: aedifion-user-api-openapi.yml
  format: yaml
  label: Aedifion User API
  slug: aedifion-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-user-api-openapi.yml
- filename: aedifion-time-series-api-openapi.yml
  format: yaml
  label: Aedifion Time Series API
  slug: aedifion-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aedifion/openapi/aedifion-time-series-api-openapi.yml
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
  domain: aedifion.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aedifion.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 10:27:44 2027 GMT
  host: www.aedifion.com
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
- cert_expires: Jan 17 07:42:37 2027 GMT
  host: docs.aedifion.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 01:40:07 2027 GMT
  host: mqtt.aedifion.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aedifion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aedifion, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aedifion
provider_slug: aedifion
slug: aedifion-domain-security
source_filename: aedifion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aedifion.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.aedifion.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 07:42:37 2027 GMT\n  hsts: false\n- host: mqtt.aedifion.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 01:40:07 2027 GMT\n  hsts: null\ndomains:\n- domain: aedifion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aedifion.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aedifion/security/aedifion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Building Automation
- Smart Buildings
- Energy Management
- IoT
- Real Estate
- HVAC
- Sustainability
- Time Series
- Analytics
- MQTT
- Building Operations
- ESG
- PropTech
- Germany
- Real-Time
---
