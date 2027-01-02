---
api_specs:
- filename: modern-dashboards-api-openapi.yml
  format: yaml
  label: Modern Dashboards API
  slug: modern-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-dashboards-api-openapi.yml
- filename: modern-events-api-openapi.yml
  format: yaml
  label: Modern Events API
  slug: modern-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-events-api-openapi.yml
- filename: modern-federation-api-openapi.yml
  format: yaml
  label: Modern Federation API
  slug: modern-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-federation-api-openapi.yml
- filename: modern-notes-api-openapi.yml
  format: yaml
  label: Modern Notes API
  slug: modern-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-notes-api-openapi.yml
- filename: modern-notifications-api-openapi.yml
  format: yaml
  label: Modern Notifications API
  slug: modern-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-notifications-api-openapi.yml
- filename: modern-technicians-api-openapi.yml
  format: yaml
  label: Modern Technicians API
  slug: modern-technicians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-technicians-api-openapi.yml
- filename: modern-users-api-openapi.yml
  format: yaml
  label: Modern Users API
  slug: modern-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-users-api-openapi.yml
- filename: modern-work-orders-api-openapi.yml
  format: yaml
  label: Modern Work Orders API
  slug: modern-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modern/openapi/modern-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modernis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 23:00:30 2027 GMT
  host: modernis.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 07:03:53 2027 GMT
  host: docs.modernis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: connect.modernis.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Modern Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modern, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Modern
provider_slug: modern
slug: modern-domain-security
source_filename: modern-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modernis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:00:30 2027 GMT\n  hsts: false\n- host: docs.modernis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:03:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: connect.modernis.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: modernis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modern/security/modern-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Heavy Equipment
- Dealership
- Field Service Management
- Work Orders
- Customer Communication
- Notification
- Partner API
---
