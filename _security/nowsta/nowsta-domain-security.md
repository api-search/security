---
api_specs:
- filename: nowsta-clients-api-openapi.yml
  format: yaml
  label: Nowsta Clients API
  slug: nowsta-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-clients-api-openapi.yml
- filename: nowsta-events-api-openapi.yml
  format: yaml
  label: Nowsta Events API
  slug: nowsta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-events-api-openapi.yml
- filename: nowsta-positions-api-openapi.yml
  format: yaml
  label: Nowsta Positions API
  slug: nowsta-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-positions-api-openapi.yml
- filename: nowsta-uniforms-api-openapi.yml
  format: yaml
  label: Nowsta Uniforms API
  slug: nowsta-uniforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-uniforms-api-openapi.yml
- filename: nowsta-venues-api-openapi.yml
  format: yaml
  label: Nowsta Venues API
  slug: nowsta-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-venues-api-openapi.yml
- filename: nowsta-workers-api-openapi.yml
  format: yaml
  label: Nowsta Workers API
  slug: nowsta-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-workers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nowsta.com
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: archive.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 11:45:27 2027 GMT
  host: www.nowsta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:02:42 2027 GMT
  host: web.archive.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 10:58:00 2027 GMT
  host: api.nowsta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nowsta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nowsta, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nowsta
provider_slug: nowsta
slug: nowsta-domain-security
source_filename: nowsta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nowsta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:45:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: web.archive.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:02:42 2027 GMT\n  hsts: false\n- host: api.nowsta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:58:00 2027 GMT\n  hsts: null\ndomains:\n- domain: nowsta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: archive.org\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowsta/security/nowsta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Workforce Management
- Staff Scheduling
- Shift Scheduling
- Time and Attendance
- Hourly Workforce
- Gig Work
- Event Staffing
- Hospitality
- Staffing Agency
- Vendor Management
- Payroll
- Human Resources
---
