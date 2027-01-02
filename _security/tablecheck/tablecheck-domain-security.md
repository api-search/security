---
api_specs:
- filename: tablecheck-availability-api-openapi.yml
  format: yaml
  label: TableCheck Availability API
  slug: tablecheck-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-availability-api-openapi.yml
- filename: tablecheck-blockages-api-openapi.yml
  format: yaml
  label: TableCheck Blockages API
  slug: tablecheck-blockages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-blockages-api-openapi.yml
- filename: tablecheck-calendar-api-openapi.yml
  format: yaml
  label: TableCheck Calendar API
  slug: tablecheck-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-calendar-api-openapi.yml
- filename: tablecheck-customers-api-openapi.yml
  format: yaml
  label: TableCheck Customers API
  slug: tablecheck-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-customers-api-openapi.yml
- filename: tablecheck-franchises-api-openapi.yml
  format: yaml
  label: TableCheck Franchises API
  slug: tablecheck-franchises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-franchises-api-openapi.yml
- filename: tablecheck-membership-programs-api-openapi.yml
  format: yaml
  label: TableCheck Membership Programs API
  slug: tablecheck-membership-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-membership-programs-api-openapi.yml
- filename: tablecheck-memberships-api-openapi.yml
  format: yaml
  label: TableCheck Memberships API
  slug: tablecheck-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-memberships-api-openapi.yml
- filename: tablecheck-pos-journals-api-openapi.yml
  format: yaml
  label: TableCheck Pos Journals API
  slug: tablecheck-pos-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-pos-journals-api-openapi.yml
- filename: tablecheck-reservation-flags-api-openapi.yml
  format: yaml
  label: TableCheck Reservation Flags API
  slug: tablecheck-reservation-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-reservation-flags-api-openapi.yml
- filename: tablecheck-reservations-api-openapi.yml
  format: yaml
  label: TableCheck Reservations API
  slug: tablecheck-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-reservations-api-openapi.yml
- filename: tablecheck-shops-api-openapi.yml
  format: yaml
  label: TableCheck Shops API
  slug: tablecheck-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-shops-api-openapi.yml
- filename: tablecheck-table-status-api-openapi.yml
  format: yaml
  label: TableCheck Table Status API
  slug: tablecheck-table-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-table-status-api-openapi.yml
- filename: tablecheck-tables-api-openapi.yml
  format: yaml
  label: TableCheck Tables API
  slug: tablecheck-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-tables-api-openapi.yml
- filename: tablecheck-timetable-api-openapi.yml
  format: yaml
  label: TableCheck Timetable API
  slug: tablecheck-timetable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecheck/openapi/tablecheck-timetable-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "buypass.com"
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tablecheck.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - google
  - twilio
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atlassian.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 24 23:59:59 2027 GMT
  host: www.tablecheck.com
  hsts: true
  hsts_max_age: 31449600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: tablecheck.atlassian.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.tablecheck.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TableCheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TableCheck, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TableCheck
provider_slug: tablecheck
slug: tablecheck-domain-security
source_filename: tablecheck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tablecheck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31449600\n- host: tablecheck.atlassian.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tablecheck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tablecheck.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"buypass.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - anthropic\n  - atlassian\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: atlassian.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tablecheck/security/tablecheck-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Restaurant
- Reservations
- Booking
- Hospitality
- Availability
- Guest CRM
- Point-of-Sale
- Japan
---
