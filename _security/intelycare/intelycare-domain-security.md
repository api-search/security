---
api_specs:
- filename: intelycare-check-in-check-out-api-openapi.yml
  format: yaml
  label: IntelyCare Check In / Check Out API
  slug: intelycare-check-in-check-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelycare/openapi/intelycare-check-in-check-out-api-openapi.yml
- filename: intelycare-shift-api-openapi.yml
  format: yaml
  label: IntelyCare Shift API
  slug: intelycare-shift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelycare/openapi/intelycare-shift-api-openapi.yml
- filename: intelycare-webhook-events-api-openapi.yml
  format: yaml
  label: IntelyCare Webhook Events API
  slug: intelycare-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelycare/openapi/intelycare-webhook-events-api-openapi.yml
- filename: intelycare-time-card-api-openapi.yml
  format: yaml
  label: IntelyCare Time Card API
  slug: intelycare-time-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelycare/openapi/intelycare-time-card-api-openapi.yml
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
  domain: intelycare.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 23 10:55:29 2027 GMT
  host: www.intelycare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 19:24:21 2027 GMT
  host: apidocs.intelycare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.intelycare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IntelyCare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IntelyCare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IntelyCare
provider_slug: intelycare
slug: intelycare-domain-security
source_filename: intelycare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intelycare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 10:55:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.intelycare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:24:21 2027 GMT\n  hsts: false\n- host: api.intelycare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: intelycare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/intelycare/security/intelycare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Healthcare Staffing
- Nursing
- Workforce Management
- Scheduling
- Shift Management
- Timekeeping
- Marketplace
- Webhook
- Per Diem
- Credentialing
- Post-Acute Care
---
