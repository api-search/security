---
api_specs:
- filename: memfault-auth-api-openapi.yml
  format: yaml
  label: Memfault Auth API
  slug: memfault-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-auth-api-openapi.yml
- filename: memfault-chunks-api-openapi.yml
  format: yaml
  label: Memfault Chunks Ingestion API
  slug: memfault-chunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-chunks-api-openapi.yml
- filename: memfault-cohorts-api-openapi.yml
  format: yaml
  label: Memfault Cohorts API
  slug: memfault-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-cohorts-api-openapi.yml
- filename: memfault-deployments-api-openapi.yml
  format: yaml
  label: Memfault Deployments API
  slug: memfault-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-deployments-api-openapi.yml
- filename: memfault-devices-api-openapi.yml
  format: yaml
  label: Memfault Devices API
  slug: memfault-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-devices-api-openapi.yml
- filename: memfault-files-api-openapi.yml
  format: yaml
  label: Memfault Files API
  slug: memfault-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-files-api-openapi.yml
- filename: memfault-issues-api-openapi.yml
  format: yaml
  label: Memfault Issues API
  slug: memfault-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-issues-api-openapi.yml
- filename: memfault-organizations-api-openapi.yml
  format: yaml
  label: Memfault Organizations API
  slug: memfault-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-organizations-api-openapi.yml
- filename: memfault-projects-api-openapi.yml
  format: yaml
  label: Memfault Projects API
  slug: memfault-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-projects-api-openapi.yml
- filename: memfault-releases-api-openapi.yml
  format: yaml
  label: Memfault Releases API
  slug: memfault-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-releases-api-openapi.yml
- filename: memfault-software-api-openapi.yml
  format: yaml
  label: Memfault Software API
  slug: memfault-software-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memfault/openapi/memfault-software-api-openapi.yml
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
  domain: memfault.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb  8 14:01:30 2027 GMT
  host: memfault.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 00:41:07 2027 GMT
  host: api-docs.memfault.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.memfault.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Memfault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Memfault, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Memfault
provider_slug: memfault
slug: memfault-domain-security
source_filename: memfault-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memfault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:01:30 2027 GMT\n  hsts: null\n- host: api-docs.memfault.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:41:07 2027 GMT\n  hsts: false\n- host: api.memfault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: memfault.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memfault/security/memfault-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Alerts
- Android
- Crash Reporting
- Device Management
- Embedded
- Embedded Linux
- Firmware
- IoT
- Logging
- MCU
- Metrics
- Observability
- OTA
- Reliability
---
