---
api_specs:
- filename: steelcase-bookings-api-openapi.yml
  format: yaml
  label: Steelcase Bookings API
  slug: steelcase-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steelcase/openapi/steelcase-bookings-api-openapi.yml
- filename: steelcase-rooms-api-openapi.yml
  format: yaml
  label: Steelcase Rooms API
  slug: steelcase-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steelcase/openapi/steelcase-rooms-api-openapi.yml
- filename: steelcase-status-api-openapi.yml
  format: yaml
  label: Steelcase Status API
  slug: steelcase-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steelcase/openapi/steelcase-status-api-openapi.yml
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
  domain: steelcase.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: roomwizard.local
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.steelcase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: roomwizard.local
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Steelcase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steelcase, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Steelcase
provider_slug: steelcase
slug: steelcase-domain-security
source_filename: steelcase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.steelcase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: false\n- host: roomwizard.local\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: steelcase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: roomwizard.local\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steelcase/security/steelcase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Office Furniture
- Workplace
- Room Scheduling
- Facilities Management
- IoT
- Smart Office
- Fortune 1000
---
