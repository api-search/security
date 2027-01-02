---
api_specs:
- filename: nortech-asset-api-openapi.yml
  format: yaml
  label: Nortech Asset API
  slug: nortech-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-asset-api-openapi.yml
- filename: nortech-deriver-api-openapi.yml
  format: yaml
  label: Nortech Deriver API
  slug: nortech-deriver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-deriver-api-openapi.yml
- filename: nortech-division-api-openapi.yml
  format: yaml
  label: Nortech Division API
  slug: nortech-division-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-division-api-openapi.yml
- filename: nortech-health-api-openapi.yml
  format: yaml
  label: Nortech Health API
  slug: nortech-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-health-api-openapi.yml
- filename: nortech-historical-data-api-openapi.yml
  format: yaml
  label: Nortech Historical Data API
  slug: nortech-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-historical-data-api-openapi.yml
- filename: nortech-import-data-api-openapi.yml
  format: yaml
  label: Nortech Import Data API
  slug: nortech-import-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-import-data-api-openapi.yml
- filename: nortech-live-data-api-openapi.yml
  format: yaml
  label: Nortech Live Data API
  slug: nortech-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-live-data-api-openapi.yml
- filename: nortech-me-api-openapi.yml
  format: yaml
  label: Nortech Me API
  slug: nortech-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-me-api-openapi.yml
- filename: nortech-mqtt-live-data-api-openapi.yml
  format: yaml
  label: Nortech MQTT Live Data API
  slug: nortech-mqtt-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-mqtt-live-data-api-openapi.yml
- filename: nortech-signal-api-openapi.yml
  format: yaml
  label: Nortech Signal API
  slug: nortech-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-signal-api-openapi.yml
- filename: nortech-unit-api-openapi.yml
  format: yaml
  label: Nortech Unit API
  slug: nortech-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-unit-api-openapi.yml
- filename: nortech-workspace-api-openapi.yml
  format: yaml
  label: Nortech Workspace API
  slug: nortech-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nortech/openapi/nortech-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nortech.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nor.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 11:45:38 2027 GMT
  host: nortech.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 03:43:29 2027 GMT
  host: docs.apps.nor.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 04:39:12 2027 GMT
  host: api.apps.nor.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nortech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nortech, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nortech
provider_slug: nortech
slug: nortech-domain-security
source_filename: nortech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nortech.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:45:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.apps.nor.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:43:29 2027 GMT\n  hsts: false\n- host: api.apps.nor.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:39:12 2027 GMT\n  hsts: false\ndomains:\n- domain: nortech.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nor.tech\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nortech/security/nortech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Industrial IoT
- Maritime
- Operational Data
- Time Series
- Sensors
- Data Infrastructure
- Real-Time
---
