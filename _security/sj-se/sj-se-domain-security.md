---
api_specs:
- filename: sj-se-availabilities-api-openapi.yml
  format: yaml
  label: SJ Availabilities API
  slug: sj-se-availabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-availabilities-api-openapi.yml
- filename: sj-se-booking-api-openapi.yml
  format: yaml
  label: SJ Booking API
  slug: sj-se-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-booking-api-openapi.yml
- filename: sj-se-bookings-api-openapi.yml
  format: yaml
  label: SJ Bookings API
  slug: sj-se-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-bookings-api-openapi.yml
- filename: sj-se-contacts-api-openapi.yml
  format: yaml
  label: SJ Contacts API
  slug: sj-se-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-contacts-api-openapi.yml
- filename: sj-se-exchange-offers-api-openapi.yml
  format: yaml
  label: SJ Exchange Offers API
  slug: sj-se-exchange-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-exchange-offers-api-openapi.yml
- filename: sj-se-exchange-operations-api-openapi.yml
  format: yaml
  label: SJ Exchange Operations API
  slug: sj-se-exchange-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-exchange-operations-api-openapi.yml
- filename: sj-se-fulfillments-api-openapi.yml
  format: yaml
  label: SJ Fulfillments API
  slug: sj-se-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-fulfillments-api-openapi.yml
- filename: sj-se-offers-api-openapi.yml
  format: yaml
  label: SJ Offers API
  slug: sj-se-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-offers-api-openapi.yml
- filename: sj-se-passenger-api-openapi.yml
  format: yaml
  label: SJ Passenger API
  slug: sj-se-passenger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-passenger-api-openapi.yml
- filename: sj-se-tenant-id-api-openapi.yml
  format: yaml
  label: SJ Tenant Id API
  slug: sj-se-tenant-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sj-se/openapi/sj-se-tenant-id-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sj.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - miro
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:domains@microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoftonline.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 13:49:21 2027 GMT
  host: sj.se
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 02:26:20 2027 GMT
  host: developer.sj.se
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: login.microsoftonline.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SJ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SJ, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SJ
provider_slug: sj-se
slug: sj-se-domain-security
source_filename: sj-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sj.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:49:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.sj.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 02:26:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: login.microsoftonline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sj.se\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: microsoftonline.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:domains@microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sj-se/security/sj-se-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
