---
api_specs:
- filename: ensights-authentication-api-openapi.yml
  format: yaml
  label: enSights Authentication API
  slug: ensights-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-authentication-api-openapi.yml
- filename: ensights-fleets-management-api-openapi.yml
  format: yaml
  label: enSights Fleets Management API
  slug: ensights-fleets-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-fleets-management-api-openapi.yml
- filename: ensights-insights-alerts-api-openapi.yml
  format: yaml
  label: enSights Insights & Alerts API
  slug: ensights-insights-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-insights-alerts-api-openapi.yml
- filename: ensights-maintenance-api-openapi.yml
  format: yaml
  label: enSights Maintenance API
  slug: ensights-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-maintenance-api-openapi.yml
- filename: ensights-solar-api-openapi.yml
  format: yaml
  label: enSights Solar API
  slug: ensights-solar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-solar-api-openapi.yml
- filename: ensights-storage-api-openapi.yml
  format: yaml
  label: enSights Storage API
  slug: ensights-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ensights/openapi/ensights-storage-api-openapi.yml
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
  domain: ensights.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - stripe
hosts:
- cert_expires: Jan 18 10:31:40 2027 GMT
  host: ensights.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 01:25:57 2027 GMT
  host: docs.ensights.ai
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
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: external-api.ensights.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: enSights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for enSights, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: enSights
provider_slug: ensights
slug: ensights-domain-security
source_filename: ensights-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ensights.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:31:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ensights.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:25:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: external-api.ensights.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ensights.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ensights/security/ensights-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Analytics
- Artificial Intelligence
- Energy Management
- Business Intelligence
---
