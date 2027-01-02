---
api_specs:
- filename: zamna-session-api-openapi.yml
  format: yaml
  label: Zamna Session API
  slug: zamna-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamna/openapi/zamna-session-api-openapi.yml
- filename: zamna-start-api-openapi.yml
  format: yaml
  label: Zamna Start API
  slug: zamna-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamna/openapi/zamna-start-api-openapi.yml
- filename: zamna-start-with-booking-id-and-surname-api-openapi.yml
  format: yaml
  label: Zamna Start With Booking Id And Surname API
  slug: zamna-start-with-booking-id-and-surname-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamna/openapi/zamna-start-with-booking-id-and-surname-api-openapi.yml
- filename: zamna-start2-api-openapi.yml
  format: yaml
  label: Zamna Start2 API
  slug: zamna-start2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamna/openapi/zamna-start2-api-openapi.yml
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
  domain: zamna.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr 20 04:40:51 2027 GMT
  host: zamna.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 23:59:59 2027 GMT
  host: dev.zamna.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 01:17:35 2027 GMT
  host: paxcheck-app-dev.staging.zamna.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zamna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zamna, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zamna
provider_slug: zamna
slug: zamna-domain-security
source_filename: zamna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zamna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 04:40:51 2027 GMT\n  hsts: false\n- host: dev.zamna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: false\n- host: paxcheck-app-dev.staging.zamna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 01:17:35 2027 GMT\n  hsts: null\ndomains:\n- domain: zamna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zamna/security/zamna-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Aviation
- Travel
- Identity Verification
- Digital Identity
- Passenger Processing
- Airlines
- Border Security
- Document Verification
- KYC
---
