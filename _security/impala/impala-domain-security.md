---
api_specs:
- filename: impala-bookings-api-openapi.yml
  format: yaml
  label: Impala Bookings API
  slug: impala-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impala/openapi/impala-bookings-api-openapi.yml
- filename: impala-hotels-api-openapi.yml
  format: yaml
  label: Impala Hotels API
  slug: impala-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impala/openapi/impala-hotels-api-openapi.yml
- filename: impala-rate-calendar-api-openapi.yml
  format: yaml
  label: Impala Rate Calendar API
  slug: impala-rate-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impala/openapi/impala-rate-calendar-api-openapi.yml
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
  domain: impala.travel
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@postman.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jan 24 00:19:37 2027 GMT
  host: impala.travel
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:59:30 2027 GMT
  host: www.postman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 00:19:37 2027 GMT
  host: api.impala.travel
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Impala Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impala, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Impala
provider_slug: impala
slug: impala-domain-security
source_filename: impala-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: impala.travel\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:19:37 2027 GMT\n  hsts: null\n- host: www.postman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.impala.travel\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:19:37 2027 GMT\n  hsts: null\ndomains:\n- domain: impala.travel\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: postman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@postman.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impala/security/impala-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hotels
- Travel
- Booking
- Hospitality
- Payments
- Defunct
---
