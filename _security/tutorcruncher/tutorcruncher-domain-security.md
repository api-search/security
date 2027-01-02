---
api_specs:
- filename: tutorcruncher-agents-api-openapi.yml
  format: yaml
  label: TutorCruncher Agents API
  slug: tutorcruncher-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-agents-api-openapi.yml
- filename: tutorcruncher-appointments-api-openapi.yml
  format: yaml
  label: TutorCruncher Appointments API
  slug: tutorcruncher-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-appointments-api-openapi.yml
- filename: tutorcruncher-clients-api-openapi.yml
  format: yaml
  label: TutorCruncher Clients API
  slug: tutorcruncher-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-clients-api-openapi.yml
- filename: tutorcruncher-contractors-api-openapi.yml
  format: yaml
  label: TutorCruncher Contractors API
  slug: tutorcruncher-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-contractors-api-openapi.yml
- filename: tutorcruncher-invoices-api-openapi.yml
  format: yaml
  label: TutorCruncher Invoices API
  slug: tutorcruncher-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-invoices-api-openapi.yml
- filename: tutorcruncher-payments-api-openapi.yml
  format: yaml
  label: TutorCruncher Payments API
  slug: tutorcruncher-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-payments-api-openapi.yml
- filename: tutorcruncher-recipients-api-openapi.yml
  format: yaml
  label: TutorCruncher Recipients API
  slug: tutorcruncher-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-recipients-api-openapi.yml
- filename: tutorcruncher-reference-api-openapi.yml
  format: yaml
  label: TutorCruncher Reference API
  slug: tutorcruncher-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-reference-api-openapi.yml
- filename: tutorcruncher-services-api-openapi.yml
  format: yaml
  label: TutorCruncher Services API
  slug: tutorcruncher-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-services-api-openapi.yml
- filename: tutorcruncher-webhooks-api-openapi.yml
  format: yaml
  label: TutorCruncher Webhooks API
  slug: tutorcruncher-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorcruncher/openapi/tutorcruncher-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tutorcruncher.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb 15 10:24:45 2027 GMT
  host: tutorcruncher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 16:55:30 2027 GMT
  host: api.tutorcruncher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 06:15:39 2027 GMT
  host: app.tutorcruncher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TutorCruncher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TutorCruncher, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TutorCruncher
provider_slug: tutorcruncher
slug: tutorcruncher-domain-security
source_filename: tutorcruncher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tutorcruncher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:24:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tutorcruncher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:55:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.tutorcruncher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:15:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tutorcruncher.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tutorcruncher/security/tutorcruncher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Tutoring
- Education
- Business Management
- Scheduling
- Invoicing
- Payments
- EdTech
---
