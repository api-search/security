---
api_specs:
- filename: abb-com-auth-api-openapi.yml
  format: yaml
  label: ABB Auth API
  slug: abb-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-auth-api-openapi.yml
- filename: abb-com-companies-api-openapi.yml
  format: yaml
  label: ABB Companies API
  slug: abb-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-companies-api-openapi.yml
- filename: abb-com-devices-api-openapi.yml
  format: yaml
  label: ABB Devices API
  slug: abb-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-devices-api-openapi.yml
- filename: abb-com-drives-api-openapi.yml
  format: yaml
  label: ABB Drives API
  slug: abb-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-drives-api-openapi.yml
- filename: abb-com-experimental-api-api-openapi.yml
  format: yaml
  label: ABB experimental API
  slug: abb-com-experimental-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-experimental-api-api-openapi.yml
- filename: abb-com-locations-api-openapi.yml
  format: yaml
  label: ABB Locations API
  slug: abb-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-locations-api-openapi.yml
- filename: abb-com-maintenanceplans-api-openapi.yml
  format: yaml
  label: ABB Maintenance Plans API
  slug: abb-com-maintenanceplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-maintenanceplans-api-openapi.yml
- filename: abb-com-rest-api-openapi.yml
  format: yaml
  label: ABB Rest API
  slug: abb-com-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-rest-api-openapi.yml
- filename: abb-com-serviceevents-api-openapi.yml
  format: yaml
  label: ABB Service Events API
  slug: abb-com-serviceevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-serviceevents-api-openapi.yml
- filename: abb-com-sites-api-openapi.yml
  format: yaml
  label: ABB Sites API
  slug: abb-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-sites-api-openapi.yml
- filename: abb-com-user-api-openapi.yml
  format: yaml
  label: ABB User API
  slug: abb-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-user-api-openapi.yml
- filename: abb-com-users-api-openapi.yml
  format: yaml
  label: ABB Users API
  slug: abb-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-api-openapi.yml
- filename: abb-com-users-data-api-openapi.yml
  format: yaml
  label: ABB Users / Data API
  slug: abb-com-users-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-data-api-openapi.yml
- filename: abb-com-values-api-openapi.yml
  format: yaml
  label: ABB Values API
  slug: abb-com-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-values-api-openapi.yml
- filename: abb-com-ws-api-openapi.yml
  format: yaml
  label: ABB Ws API
  slug: abb-com-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-ws-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abb.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: abb.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ABB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ABB
provider_slug: abb-com
slug: abb-com-domain-security
source_filename: abb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: abb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abb-com/security/abb-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electrification
- Automation
- Smart Buildings
- Home Automation
- Energy Management
- Industrial
- IoT
- Drives
---
