---
api_specs:
- filename: acall-event-api-api-openapi.yml
  format: yaml
  label: Acall Event API
  slug: acall-event-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-event-api-api-openapi.yml
- filename: acall-facility-api-api-openapi.yml
  format: yaml
  label: Acall Facility API
  slug: acall-facility-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-facility-api-api-openapi.yml
- filename: acall-gate-api-api-openapi.yml
  format: yaml
  label: Acall Gate API
  slug: acall-gate-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-gate-api-api-openapi.yml
- filename: acall-spot-api-api-openapi.yml
  format: yaml
  label: Acall Spot API
  slug: acall-spot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-spot-api-api-openapi.yml
- filename: acall-spot-reservation-api-api-openapi.yml
  format: yaml
  label: Acall Spot Reservation API
  slug: acall-spot-reservation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-spot-reservation-api-api-openapi.yml
- filename: acall-user-api-api-openapi.yml
  format: yaml
  label: Acall User API
  slug: acall-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acall/openapi/acall-user-api-api-openapi.yml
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
  domain: acall.inc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workstyleos.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jun 13 09:59:16 2027 GMT
  host: www.acall.inc
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 13:01:52 2027 GMT
  host: www.workstyleos.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.workstyleos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acall, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Acall
provider_slug: acall
slug: acall-domain-security
source_filename: acall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acall.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 09:59:16 2027 GMT\n  hsts: false\n- host: www.workstyleos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 13:01:52 2027 GMT\n  hsts: false\n- host: api.workstyleos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: acall.inc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workstyleos.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acall/security/acall-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Workplace Management
- Visitor Management
- Meeting Room Booking
- Desk Booking
- Hybrid Work
- Access Control
- Facilities
- Smart Office
- Japan
- Software-as-a-Service
---
