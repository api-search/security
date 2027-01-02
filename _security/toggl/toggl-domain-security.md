---
api_specs:
- filename: toggl-me-api-openapi.yml
  format: yaml
  label: Toggl Track Me API
  slug: toggl-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toggl/openapi/toggl-me-api-openapi.yml
- filename: toggl-reports-api-openapi.yml
  format: yaml
  label: Toggl Track Reports API
  slug: toggl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toggl/openapi/toggl-reports-api-openapi.yml
- filename: toggl-time-entries-api-openapi.yml
  format: yaml
  label: Toggl Track Time Entries API
  slug: toggl-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toggl/openapi/toggl-time-entries-api-openapi.yml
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
  domain: toggl.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 16:22:20 2027 GMT
  host: toggl.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 23:35:55 2027 GMT
  host: engineering.toggl.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 04:05:49 2027 GMT
  host: api.track.toggl.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toggl Track Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toggl Track, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Toggl Track
provider_slug: toggl
slug: toggl-domain-security
source_filename: toggl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toggl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:22:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: engineering.toggl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:35:55 2027 GMT\n  hsts: false\n- host: api.track.toggl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:05:49 2027 GMT\n  hsts: null\ndomains:\n- domain: toggl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toggl/security/toggl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Time Tracking
- Productivity
- Project Management
- Billing
- Reporting
- Workforce Management
---
