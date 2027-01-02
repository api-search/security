---
api_specs:
- filename: qminder-appointments-api-openapi.yml
  format: yaml
  label: Qminder Appointments API
  slug: qminder-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-appointments-api-openapi.yml
- filename: qminder-input-fields-api-openapi.yml
  format: yaml
  label: Qminder Input Fields API
  slug: qminder-input-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-input-fields-api-openapi.yml
- filename: qminder-lines-api-openapi.yml
  format: yaml
  label: Qminder Lines API
  slug: qminder-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-lines-api-openapi.yml
- filename: qminder-locations-api-openapi.yml
  format: yaml
  label: Qminder Locations API
  slug: qminder-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-locations-api-openapi.yml
- filename: qminder-tickets-api-openapi.yml
  format: yaml
  label: Qminder Tickets API
  slug: qminder-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-tickets-api-openapi.yml
- filename: qminder-users-api-openapi.yml
  format: yaml
  label: Qminder Users API
  slug: qminder-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-users-api-openapi.yml
- filename: qminder-webhooks-api-openapi.yml
  format: yaml
  label: Qminder Webhooks API
  slug: qminder-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-webhooks-api-openapi.yml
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
  domain: qminder.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: www.qminder.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 14:03:08 2027 GMT
  host: developer.qminder.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 00:10:13 2027 GMT
  host: api.qminder.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qminder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qminder, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qminder
provider_slug: qminder
slug: qminder-domain-security
source_filename: qminder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qminder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.qminder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:03:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.qminder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 00:10:13 2027 GMT\n  hsts: null\ndomains:\n- domain: qminder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/qminder/security/qminder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Queue Management
- Appointment Scheduling
- Visitor Management
- Customer Experience
- REST
- GraphQL
- Webhook
- Software-as-a-Service
- Scheduling
---
