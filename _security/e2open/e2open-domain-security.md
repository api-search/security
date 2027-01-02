---
api_specs:
- filename: e2open-bookings-api-openapi.yml
  format: yaml
  label: e2open Bookings API
  slug: e2open-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2open/openapi/e2open-bookings-api-openapi.yml
- filename: e2open-schedules-api-openapi.yml
  format: yaml
  label: e2open Schedules API
  slug: e2open-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2open/openapi/e2open-schedules-api-openapi.yml
- filename: e2open-shipping-instructions-api-openapi.yml
  format: yaml
  label: e2open Shipping Instructions API
  slug: e2open-shipping-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2open/openapi/e2open-shipping-instructions-api-openapi.yml
- filename: e2open-tracking-api-openapi.yml
  format: yaml
  label: e2open Tracking API
  slug: e2open-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2open/openapi/e2open-tracking-api-openapi.yml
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
  domain: e2open.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inttra.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - postman
hosts:
- cert_expires: Feb 11 20:18:05 2027 GMT
  host: www.e2open.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 16:51:04 2027 GMT
  host: apidocs.inttra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 16:49:39 2027 GMT
  host: api.e2open.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: E2open Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for E2open, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: E2open
provider_slug: e2open
slug: e2open-domain-security
source_filename: e2open-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.e2open.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:18:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.inttra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:51:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.e2open.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:49:39 2027 GMT\n  hsts: null\ndomains:\n- domain: e2open.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: inttra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/e2open/security/e2open-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Supply Chain
- Transportation
- Booking
- Visibility
---
