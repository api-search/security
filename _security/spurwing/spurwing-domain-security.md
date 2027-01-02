---
api_specs:
- filename: spurwing-appointments-api-openapi.yml
  format: yaml
  label: Spurwing Appointments API
  slug: spurwing-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spurwing/openapi/spurwing-appointments-api-openapi.yml
- filename: spurwing-availability-api-openapi.yml
  format: yaml
  label: Spurwing Availability API
  slug: spurwing-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spurwing/openapi/spurwing-availability-api-openapi.yml
- filename: spurwing-services-api-openapi.yml
  format: yaml
  label: Spurwing Services API
  slug: spurwing-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spurwing/openapi/spurwing-services-api-openapi.yml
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
  domain: spurwing.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.spurwing.io
  https: false
  https_record:
    present: false
- host: docs.spurwing.io
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- host: api.spurwing.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spurwing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spurwing, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Spurwing
provider_slug: spurwing
slug: spurwing-domain-security
source_filename: spurwing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spurwing.io\n  https_record:\n    present: false\n  https: false\n- host: docs.spurwing.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: api.spurwing.io\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: spurwing.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spurwing/security/spurwing-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Scheduling
- Appointments
- Booking
- Calendar
- Availability
---
