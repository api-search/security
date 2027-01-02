---
api_specs:
- filename: airbrake-activities-api-openapi.yml
  format: yaml
  label: Airbrake Activities API
  slug: airbrake-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-activities-api-openapi.yml
- filename: airbrake-deploys-api-openapi.yml
  format: yaml
  label: Airbrake Deploys API
  slug: airbrake-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-deploys-api-openapi.yml
- filename: airbrake-groups-api-openapi.yml
  format: yaml
  label: Airbrake Groups API
  slug: airbrake-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-groups-api-openapi.yml
- filename: airbrake-ios-crash-reports-api-openapi.yml
  format: yaml
  label: Airbrake iOS Crash Reports API
  slug: airbrake-ios-crash-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-ios-crash-reports-api-openapi.yml
- filename: airbrake-notices-api-openapi.yml
  format: yaml
  label: Airbrake Notices API
  slug: airbrake-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-notices-api-openapi.yml
- filename: airbrake-performance-api-openapi.yml
  format: yaml
  label: Airbrake Performance API
  slug: airbrake-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-performance-api-openapi.yml
- filename: airbrake-projects-api-openapi.yml
  format: yaml
  label: Airbrake Projects API
  slug: airbrake-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-projects-api-openapi.yml
- filename: airbrake-sessions-api-openapi.yml
  format: yaml
  label: Airbrake Sessions API
  slug: airbrake-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-sessions-api-openapi.yml
- filename: airbrake-source-maps-api-openapi.yml
  format: yaml
  label: Airbrake Source Maps API
  slug: airbrake-source-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbrake/openapi/airbrake-source-maps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@airbrake.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airbrake.io
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 17 07:12:15 2027 GMT
  host: www.airbrake.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: docs.airbrake.io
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
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.airbrake.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airbrake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airbrake, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Airbrake
provider_slug: airbrake
slug: airbrake-domain-security
source_filename: airbrake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airbrake.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.airbrake.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\n- host: api.airbrake.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: airbrake.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@airbrake.io\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airbrake/security/airbrake-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Error Monitoring
- Application Performance Monitoring
- Observability
- DevOps
- Logging
- Exception Tracking
---
