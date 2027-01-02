---
api_specs:
- filename: launch27-account-api-openapi.yml
  format: yaml
  label: Launch27 Account API
  slug: launch27-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-account-api-openapi.yml
- filename: launch27-authentication-api-openapi.yml
  format: yaml
  label: Launch27 Authentication API
  slug: launch27-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-authentication-api-openapi.yml
- filename: launch27-booking-helpers-api-openapi.yml
  format: yaml
  label: Launch27 Booking Helpers API
  slug: launch27-booking-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-booking-helpers-api-openapi.yml
- filename: launch27-customer-bookings-api-openapi.yml
  format: yaml
  label: Launch27 Customer Bookings API
  slug: launch27-customer-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-customer-bookings-api-openapi.yml
- filename: launch27-guest-booking-api-openapi.yml
  format: yaml
  label: Launch27 Guest Booking API
  slug: launch27-guest-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-guest-booking-api-openapi.yml
- filename: launch27-policy-api-openapi.yml
  format: yaml
  label: Launch27 Policy API
  slug: launch27-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launch27/openapi/launch27-policy-api-openapi.yml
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
  domain: launch27.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:root@bitbucket.org"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitbucket.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Feb 28 19:25:13 2027 GMT
  host: www.launch27.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 23:35:08 2027 GMT
  host: bitbucket.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Launch27 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Launch27, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Launch27
provider_slug: launch27
slug: launch27-domain-security
source_filename: launch27-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.launch27.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:25:13 2027 GMT\n  hsts: false\n- host: bitbucket.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:35:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: launch27.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bitbucket.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:root@bitbucket.org\"\n  - 0 issue\
  \ \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/launch27/security/launch27-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Home Services
- Cleaning Services
- Booking
- Scheduling
- Fullsteam
- Vonigo
- Real-Time
---
