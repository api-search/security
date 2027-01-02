---
api_specs:
- filename: cronofy-availability-api-openapi.yml
  format: yaml
  label: Cronofy Availability API
  slug: cronofy-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronofy/openapi/cronofy-availability-api-openapi.yml
- filename: cronofy-calendars-api-openapi.yml
  format: yaml
  label: Cronofy Calendars API
  slug: cronofy-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronofy/openapi/cronofy-calendars-api-openapi.yml
- filename: cronofy-events-api-openapi.yml
  format: yaml
  label: Cronofy Events API
  slug: cronofy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronofy/openapi/cronofy-events-api-openapi.yml
- filename: cronofy-push-notifications-api-openapi.yml
  format: yaml
  label: Cronofy Push Notifications API
  slug: cronofy-push-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronofy/openapi/cronofy-push-notifications-api-openapi.yml
- filename: cronofy-smart-invites-api-openapi.yml
  format: yaml
  label: Cronofy Smart Invites API
  slug: cronofy-smart-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronofy/openapi/cronofy-smart-invites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:ops@cronofy.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cronofy.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - hubspot
hosts:
- cert_expires: Jan 17 21:43:21 2027 GMT
  host: www.cronofy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: docs.cronofy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.cronofy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cronofy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cronofy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cronofy
provider_slug: cronofy
slug: cronofy-domain-security
source_filename: cronofy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cronofy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cronofy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cronofy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cronofy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:ops@cronofy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cronofy/security/cronofy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Scheduling
- Calendar
- Availability
- Booking
- Productivity
---
