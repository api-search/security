---
api_specs:
- filename: calendar-api-ma-business-days-api-openapi.yml
  format: yaml
  label: API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python Business Days API
  slug: calendar-api-ma-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendar-api-ma/openapi/calendar-api-ma-business-days-api-openapi.yml
- filename: calendar-api-ma-holidays-api-openapi.yml
  format: yaml
  label: API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python Holidays API
  slug: calendar-api-ma-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendar-api-ma/openapi/calendar-api-ma-holidays-api-openapi.yml
- filename: calendar-api-ma-misc-api-openapi.yml
  format: yaml
  label: API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python Misc API
  slug: calendar-api-ma-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendar-api-ma/openapi/calendar-api-ma-misc-api-openapi.yml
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
  domain: calendar-api.ma
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 26 14:33:41 2027 GMT
  host: www.calendar-api.ma
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 16:52:45 2027 GMT
  host: docs.calendar-api.ma
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: API Calendrier Marocain | Jours Fériés & Ouvrables REST + SDK Python
provider_slug: calendar-api-ma
slug: calendar-api-ma-domain-security
source_filename: calendar-api-ma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.calendar-api.ma\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:33:41 2027 GMT\n  hsts: null\n- host: docs.calendar-api.ma\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:52:45 2027 GMT\n  hsts: false\ndomains:\n- domain: calendar-api.ma\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calendar-api-ma/security/calendar-api-ma-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Holidays
- Morocco
- Calendar
- Business Days
- Date Utilities
- Data Engineering
- ETL
- Python SDK
- Localization
- Reference Data
- Public Holidays
- Scheduling
---
