---
api_specs:
- filename: nisebookings-com-availability-api-openapi.yml
  format: yaml
  label: nisebookings Availability API
  slug: nisebookings-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-availability-api-openapi.yml
- filename: nisebookings-com-bookings-api-openapi.yml
  format: yaml
  label: nisebookings Bookings API
  slug: nisebookings-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-bookings-api-openapi.yml
- filename: nisebookings-com-catalogue-api-openapi.yml
  format: yaml
  label: nisebookings Catalogue API
  slug: nisebookings-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-catalogue-api-openapi.yml
- filename: nisebookings-com-events-api-openapi.yml
  format: yaml
  label: nisebookings Events API
  slug: nisebookings-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-events-api-openapi.yml
- filename: nisebookings-com-packages-api-openapi.yml
  format: yaml
  label: nisebookings Packages API
  slug: nisebookings-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-packages-api-openapi.yml
- filename: nisebookings-com-payments-api-openapi.yml
  format: yaml
  label: nisebookings Payments API
  slug: nisebookings-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-payments-api-openapi.yml
- filename: nisebookings-com-sandbox-api-openapi.yml
  format: yaml
  label: nisebookings Sandbox API
  slug: nisebookings-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-sandbox-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nisebookings.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 16:24:08 2027 GMT
  host: nisebookings.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 16:24:07 2027 GMT
  host: guide.nisebookings.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 11 05:08:22 2027 GMT
  host: app.nisebookings.com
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
name: nisebookings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nisebookings, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: nisebookings
provider_slug: nisebookings-com
slug: nisebookings-com-domain-security
source_filename: nisebookings-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nisebookings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:24:08 2027 GMT\n  hsts: false\n- host: guide.nisebookings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:24:07 2027 GMT\n  hsts: false\n- host: app.nisebookings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 05:08:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nisebookings.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nisebookings-com/security/nisebookings-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Booking
- Software-as-a-Service
- Scheduling
- Payments
---
