---
api_specs:
- filename: tesla-energy-backup-api-openapi.yml
  format: yaml
  label: Tesla Energy Backup API
  slug: tesla-energy-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-backup-api-openapi.yml
- filename: tesla-energy-history-api-openapi.yml
  format: yaml
  label: Tesla Energy History API
  slug: tesla-energy-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-history-api-openapi.yml
- filename: tesla-energy-live-status-api-openapi.yml
  format: yaml
  label: Tesla Energy Live Status API
  slug: tesla-energy-live-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-live-status-api-openapi.yml
- filename: tesla-energy-off-grid-charging-api-openapi.yml
  format: yaml
  label: Tesla Energy Off Grid Charging API
  slug: tesla-energy-off-grid-charging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-off-grid-charging-api-openapi.yml
- filename: tesla-energy-operation-api-openapi.yml
  format: yaml
  label: Tesla Energy Operation API
  slug: tesla-energy-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-operation-api-openapi.yml
- filename: tesla-energy-products-api-openapi.yml
  format: yaml
  label: Tesla Energy Products API
  slug: tesla-energy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-products-api-openapi.yml
- filename: tesla-energy-programs-api-openapi.yml
  format: yaml
  label: Tesla Energy Programs API
  slug: tesla-energy-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-programs-api-openapi.yml
- filename: tesla-energy-site-info-api-openapi.yml
  format: yaml
  label: Tesla Energy Site Info API
  slug: tesla-energy-site-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-site-info-api-openapi.yml
- filename: tesla-energy-storm-mode-api-openapi.yml
  format: yaml
  label: Tesla Energy Storm Mode API
  slug: tesla-energy-storm-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-storm-mode-api-openapi.yml
- filename: tesla-energy-time-of-use-api-openapi.yml
  format: yaml
  label: Tesla Energy Time Of Use API
  slug: tesla-energy-time-of-use-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesla-energy/openapi/tesla-energy-time-of-use-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tesla.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: www.tesla.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: developer.tesla.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  2 23:59:59 2027 GMT
  host: fleet-api.prd.na.vn.cloud.tesla.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tesla Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tesla Energy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tesla Energy
provider_slug: tesla-energy
slug: tesla-energy-domain-security
source_filename: tesla-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tesla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\n- host: developer.tesla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: fleet-api.prd.na.vn.cloud.tesla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tesla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/tesla-energy/security/tesla-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Clean Energy
- Solar
- Battery Storage
- Powerwall
- Megapack
- Solar Roof
- Virtual Power Plant
- IoT
- Grid Services
- Home Energy
- Utility Scale
---
