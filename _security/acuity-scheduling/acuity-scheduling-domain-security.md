---
api_specs:
- filename: acuity-scheduling-asyncapi.yml
  format: yaml
  label: Acuity Scheduling Webhooks
  slug: webhooks-asyncapi
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/acuity-scheduling/refs/heads/main/openapi/acuity-scheduling-asyncapi.yml
- filename: acuity-scheduling-appointments-api-openapi.yml
  format: yaml
  label: Acuity Scheduling Appointments API
  slug: acuity-scheduling-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-scheduling/openapi/acuity-scheduling-appointments-api-openapi.yml
- filename: acuity-scheduling-meta-api-openapi.yml
  format: yaml
  label: Acuity Scheduling Meta API
  slug: acuity-scheduling-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-scheduling/openapi/acuity-scheduling-meta-api-openapi.yml
- filename: acuity-scheduling-payments-api-openapi.yml
  format: yaml
  label: Acuity Scheduling Payments API
  slug: acuity-scheduling-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuity-scheduling/openapi/acuity-scheduling-payments-api-openapi.yml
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
  domain: acuityscheduling.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - zoom
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: acuityscheduling.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:16:11 2027 GMT
  host: developers.acuityscheduling.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Acuity Scheduling Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acuity Scheduling, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Acuity Scheduling
provider_slug: acuity-scheduling
slug: acuity-scheduling-domain-security
source_filename: acuity-scheduling-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acuityscheduling.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.acuityscheduling.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:16:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acuityscheduling.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acuity-scheduling/security/acuity-scheduling-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Appointment Scheduling
- Booking
- Calendar
- Scheduling
- Squarespace
---
