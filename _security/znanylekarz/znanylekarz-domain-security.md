---
api_specs:
- filename: znanylekarz-addresses-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Addresses API
  slug: znanylekarz-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-addresses-api-openapi.yml
- filename: znanylekarz-api-notification-callbacks-api-openapi.yml
  format: yaml
  label: ZnanyLekarz API Notification Callbacks API
  slug: znanylekarz-api-notification-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-api-notification-callbacks-api-openapi.yml
- filename: znanylekarz-bookings-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Bookings API
  slug: znanylekarz-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-bookings-api-openapi.yml
- filename: znanylekarz-calendar-breaks-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Calendar Breaks API
  slug: znanylekarz-calendar-breaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-calendar-breaks-api-openapi.yml
- filename: znanylekarz-calendars-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Calendars API
  slug: znanylekarz-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-calendars-api-openapi.yml
- filename: znanylekarz-doctors-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Doctors API
  slug: znanylekarz-doctors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-doctors-api-openapi.yml
- filename: znanylekarz-facilities-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Facilities API
  slug: znanylekarz-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-facilities-api-openapi.yml
- filename: znanylekarz-insurances-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Insurances API
  slug: znanylekarz-insurances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-insurances-api-openapi.yml
- filename: znanylekarz-patient-presence-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Patient Presence API
  slug: znanylekarz-patient-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-patient-presence-api-openapi.yml
- filename: znanylekarz-services-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Services API
  slug: znanylekarz-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-services-api-openapi.yml
- filename: znanylekarz-slots-api-openapi.yml
  format: yaml
  label: ZnanyLekarz Slots API
  slug: znanylekarz-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/znanylekarz/openapi/znanylekarz-slots-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: znanylekarz.pl
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docplanner.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - openai
  - twilio
hosts:
- cert_expires: May 31 14:36:23 2027 GMT
  host: www.znanylekarz.pl
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 09:36:11 2027 GMT
  host: integrations.docplanner.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ZnanyLekarz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZnanyLekarz, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ZnanyLekarz
provider_slug: znanylekarz
slug: znanylekarz-domain-security
source_filename: znanylekarz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.znanylekarz.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 14:36:23 2027 GMT\n  hsts: false\n- host: integrations.docplanner.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 09:36:11 2027 GMT\n  hsts: false\ndomains:\n- domain: znanylekarz.pl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: docplanner.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/znanylekarz/security/znanylekarz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Health Tech
- Appointments
- Booking
- Medical
- Marketplace
- Doctors
- Scheduling
- Poland
- Practice Management
- Telehealth
---
