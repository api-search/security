---
api_specs:
- filename: ribbiot-changelog-api-openapi.yml
  format: yaml
  label: Ribbiot Changelog API
  slug: ribbiot-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-changelog-api-openapi.yml
- filename: ribbiot-customers-api-openapi.yml
  format: yaml
  label: Ribbiot Customers API
  slug: ribbiot-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-customers-api-openapi.yml
- filename: ribbiot-health-api-openapi.yml
  format: yaml
  label: Ribbiot Health API
  slug: ribbiot-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-health-api-openapi.yml
- filename: ribbiot-jobs-api-openapi.yml
  format: yaml
  label: Ribbiot Jobs API
  slug: ribbiot-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-jobs-api-openapi.yml
- filename: ribbiot-openapi-json-api-openapi.yml
  format: yaml
  label: Ribbiot Openapi.json API
  slug: ribbiot-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-openapi-json-api-openapi.yml
- filename: ribbiot-roles-api-openapi.yml
  format: yaml
  label: Ribbiot Roles API
  slug: ribbiot-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-roles-api-openapi.yml
- filename: ribbiot-status-api-openapi.yml
  format: yaml
  label: Ribbiot Status API
  slug: ribbiot-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-status-api-openapi.yml
- filename: ribbiot-users-api-openapi.yml
  format: yaml
  label: Ribbiot Users API
  slug: ribbiot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-users-api-openapi.yml
- filename: ribbiot-vendors-api-openapi.yml
  format: yaml
  label: Ribbiot Vendors API
  slug: ribbiot-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ribbiot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
hosts:
- cert_expires: Mar  6 09:22:53 2027 GMT
  host: www.ribbiot.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ribbiot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ribbiot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Ribbiot
provider_slug: ribbiot
slug: ribbiot-domain-security
source_filename: ribbiot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ribbiot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:22:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ribbiot.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ribbiot/security/ribbiot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Specialty Trades
- Equipment Management
- Job Scheduling
- Field Operations
- Mobile App
- AI Platform
---
