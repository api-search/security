---
api_specs:
- filename: opkey-apk-instrumentation-api-openapi.yml
  format: yaml
  label: Opkey Apk Instrumentation API
  slug: opkey-apk-instrumentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-apk-instrumentation-api-openapi.yml
- filename: opkey-apk-instrumentation-apis-api-openapi.yml
  format: yaml
  label: Opkey Apk Instrumentation Apis API
  slug: opkey-apk-instrumentation-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-apk-instrumentation-apis-api-openapi.yml
- filename: opkey-app-center-api-api-openapi.yml
  format: yaml
  label: Opkey App Center Api
  slug: opkey-app-center-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-app-center-api-api-openapi.yml
- filename: opkey-app-control-api-openapi.yml
  format: yaml
  label: Opkey App Control API
  slug: opkey-app-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-app-control-api-openapi.yml
- filename: opkey-appium-automation-api-openapi.yml
  format: yaml
  label: Opkey Appium Automation API
  slug: opkey-appium-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-appium-automation-api-openapi.yml
- filename: opkey-authentication-api-openapi.yml
  format: yaml
  label: Opkey Authentication API
  slug: opkey-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-authentication-api-openapi.yml
- filename: opkey-device-booking-session-api-openapi.yml
  format: yaml
  label: Opkey Device Booking & Session API
  slug: opkey-device-booking-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-device-booking-session-api-openapi.yml
- filename: opkey-device-interaction-api-openapi.yml
  format: yaml
  label: Opkey Device Interaction API
  slug: opkey-device-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-device-interaction-api-openapi.yml
- filename: opkey-file-management-api-openapi.yml
  format: yaml
  label: Opkey File Management API
  slug: opkey-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-file-management-api-openapi.yml
- filename: opkey-generic-api-openapi.yml
  format: yaml
  label: Opkey Generic API
  slug: opkey-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-generic-api-openapi.yml
- filename: opkey-network-simulation-api-openapi.yml
  format: yaml
  label: Opkey Network Simulation API
  slug: opkey-network-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-network-simulation-api-openapi.yml
- filename: opkey-performance-api-openapi.yml
  format: yaml
  label: Opkey Performance API
  slug: opkey-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-performance-api-openapi.yml
- filename: opkey-resigning-apis-api-openapi.yml
  format: yaml
  label: Opkey Resigning Apis API
  slug: opkey-resigning-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-resigning-apis-api-openapi.yml
- filename: opkey-session-media-logs-api-openapi.yml
  format: yaml
  label: Opkey Session Media & Logs API
  slug: opkey-session-media-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-session-media-logs-api-openapi.yml
- filename: opkey-xctest-automation-api-openapi.yml
  format: yaml
  label: Opkey Xctest Automation API
  slug: opkey-xctest-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opkey/openapi/opkey-xctest-automation-api-openapi.yml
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
  domain: opkey.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pcloudy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - google
hosts:
- cert_expires: Jan 23 04:33:48 2027 GMT
  host: www.opkey.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: www.pcloudy.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: device.pcloudy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Opkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opkey, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Opkey
provider_slug: opkey
slug: opkey-domain-security
source_filename: opkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opkey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:33:48 2027 GMT\n  hsts: null\n- host: www.pcloudy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: false\n- host: device.pcloudy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opkey.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pcloudy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opkey/security/opkey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Testing
- Test Automation
- Quality Assurance
- DevOps
- Continuous Integration
- Mobile Testing
- Device Cloud
- ERP
- Artificial Intelligence
- Agents
- MCP
- Developer Tools
---
