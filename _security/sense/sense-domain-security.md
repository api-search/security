---
api_specs:
- filename: sense-authentication-api-openapi.yml
  format: yaml
  label: Sense Authentication API
  slug: sense-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sense/openapi/sense-authentication-api-openapi.yml
- filename: sense-devices-api-openapi.yml
  format: yaml
  label: Sense Devices API
  slug: sense-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sense/openapi/sense-devices-api-openapi.yml
- filename: sense-history-api-openapi.yml
  format: yaml
  label: Sense History API
  slug: sense-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sense/openapi/sense-history-api-openapi.yml
- filename: sense-monitors-api-openapi.yml
  format: yaml
  label: Sense Monitors API
  slug: sense-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sense/openapi/sense-monitors-api-openapi.yml
- filename: sense-users-api-openapi.yml
  format: yaml
  label: Sense Users API
  slug: sense-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sense/openapi/sense-users-api-openapi.yml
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
  domain: sense.com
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
  - miro
hosts:
- cert_expires: Jan 31 17:45:47 2027 GMT
  host: sense.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: clientrt.sense.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.sense.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sense, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sense
provider_slug: sense
slug: sense-domain-security
source_filename: sense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:45:47 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: clientrt.sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\n- host: api.sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sense.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sense/security/sense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Home Energy Monitoring
- IoT
- Smart Home
- Electricity
- Solar
- Device Detection
- Real-Time Data
- Climate Tech
---
