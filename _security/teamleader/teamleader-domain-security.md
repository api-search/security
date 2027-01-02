---
api_specs:
- filename: teamleader-contacts-api-openapi.yml
  format: yaml
  label: Teamleader Contacts API
  slug: teamleader-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-contacts-api-openapi.yml
- filename: teamleader-daysoff-api-openapi.yml
  format: yaml
  label: Teamleader Daysoff API
  slug: teamleader-daysoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-daysoff-api-openapi.yml
- filename: teamleader-deals-api-openapi.yml
  format: yaml
  label: Teamleader Deals API
  slug: teamleader-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-deals-api-openapi.yml
- filename: teamleader-expenses-api-openapi.yml
  format: yaml
  label: Teamleader Expenses API
  slug: teamleader-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-expenses-api-openapi.yml
- filename: teamleader-files-api-openapi.yml
  format: yaml
  label: Teamleader Files API
  slug: teamleader-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-files-api-openapi.yml
- filename: teamleader-invoices-api-openapi.yml
  format: yaml
  label: Teamleader Invoices API
  slug: teamleader-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-invoices-api-openapi.yml
- filename: teamleader-leveltwoareas-api-openapi.yml
  format: yaml
  label: Teamleader Leveltwoareas API
  slug: teamleader-leveltwoareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-leveltwoareas-api-openapi.yml
- filename: teamleader-lostreasons-api-openapi.yml
  format: yaml
  label: Teamleader Lostreasons API
  slug: teamleader-lostreasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-lostreasons-api-openapi.yml
- filename: teamleader-tasks-api-openapi.yml
  format: yaml
  label: Teamleader Tasks API
  slug: teamleader-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-tasks-api-openapi.yml
- filename: teamleader-tickets-api-openapi.yml
  format: yaml
  label: Teamleader Tickets API
  slug: teamleader-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-tickets-api-openapi.yml
- filename: teamleader-ticketstatus-api-openapi.yml
  format: yaml
  label: Teamleader Ticketstatus API
  slug: teamleader-ticketstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-ticketstatus-api-openapi.yml
- filename: teamleader-timers-api-openapi.yml
  format: yaml
  label: Teamleader Timers API
  slug: teamleader-timers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-timers-api-openapi.yml
- filename: teamleader-useravailability-api-openapi.yml
  format: yaml
  label: Teamleader Useravailability API
  slug: teamleader-useravailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-useravailability-api-openapi.yml
- filename: teamleader-payment-methods-api-openapi.yml
  format: yaml
  label: Teamleader Payment Methods API
  slug: teamleader-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamleader/openapi/teamleader-payment-methods-api-openapi.yml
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
  domain: teamleader.eu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 19 05:43:40 2027 GMT
  host: www.teamleader.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: developer.focus.teamleader.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 12:45:01 2027 GMT
  host: api.focus.teamleader.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teamleader Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teamleader, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Teamleader
provider_slug: teamleader
slug: teamleader-domain-security
source_filename: teamleader-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.teamleader.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:43:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.focus.teamleader.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.focus.teamleader.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:45:01 2027 GMT\n  hsts: null\ndomains:\n- domain: teamleader.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teamleader/security/teamleader-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CRM
- Invoicing
- Project Management
- Software-as-a-Service
- Small Business
---
