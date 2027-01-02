---
api_specs:
- filename: eventxtra-attendee-api-openapi.yml
  format: yaml
  label: EventX Attendee API
  slug: eventxtra-attendee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-attendee-api-openapi.yml
- filename: eventxtra-auth-api-openapi.yml
  format: yaml
  label: EventX Auth API
  slug: eventxtra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-auth-api-openapi.yml
- filename: eventxtra-custom-field-api-openapi.yml
  format: yaml
  label: EventX Custom Field API
  slug: eventxtra-custom-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-custom-field-api-openapi.yml
- filename: eventxtra-event-api-openapi.yml
  format: yaml
  label: EventX Event API
  slug: eventxtra-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-event-api-openapi.yml
- filename: eventxtra-event-webhook-api-openapi.yml
  format: yaml
  label: EventX Event Webhook API
  slug: eventxtra-event-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-event-webhook-api-openapi.yml
- filename: eventxtra-invoice-api-openapi.yml
  format: yaml
  label: EventX Invoice API
  slug: eventxtra-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-invoice-api-openapi.yml
- filename: eventxtra-media-api-openapi.yml
  format: yaml
  label: EventX Media API
  slug: eventxtra-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-media-api-openapi.yml
- filename: eventxtra-order-api-openapi.yml
  format: yaml
  label: EventX Order API
  slug: eventxtra-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-order-api-openapi.yml
- filename: eventxtra-outreach-api-openapi.yml
  format: yaml
  label: EventX Outreach API
  slug: eventxtra-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-outreach-api-openapi.yml
- filename: eventxtra-public-api-api-openapi.yml
  format: yaml
  label: EventX Public API
  slug: eventxtra-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-public-api-api-openapi.yml
- filename: eventxtra-registration-form-api-openapi.yml
  format: yaml
  label: EventX Registration Form API
  slug: eventxtra-registration-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-form-api-openapi.yml
- filename: eventxtra-registration-order-api-openapi.yml
  format: yaml
  label: EventX Registration Order API
  slug: eventxtra-registration-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-order-api-openapi.yml
- filename: eventxtra-registration-service-api-openapi.yml
  format: yaml
  label: EventX Registration Service API
  slug: eventxtra-registration-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-service-api-openapi.yml
- filename: eventxtra-salesforce-api-openapi.yml
  format: yaml
  label: EventX Salesforce API
  slug: eventxtra-salesforce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-salesforce-api-openapi.yml
- filename: eventxtra-ticket-class-api-openapi.yml
  format: yaml
  label: EventX Ticket Class API
  slug: eventxtra-ticket-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-ticket-class-api-openapi.yml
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
  domain: eventx.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - slack
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 19 10:48:21 2027 GMT
  host: eventx.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: eventx-hq.gitbook.io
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
- cert_expires: Jan 22 14:14:28 2027 GMT
  host: esaas-api.eventx.io
  hsts: null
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
name: EventX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EventX, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EventX
provider_slug: eventxtra
slug: eventxtra-domain-security
source_filename: eventxtra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eventx.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:48:21 2027 GMT\n  hsts: false\n- host: eventx-hq.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: esaas-api.eventx.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:14:28 2027 GMT\n  hsts: null\ndomains:\n- domain: eventx.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - slack\n  - stripe\n  -\
  \ twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eventxtra/security/eventxtra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Event Management
- Event Registration
- Ticketing
- Check-in
- Event Marketing
- Virtual Events
- Webhook
- OpenAPI
- MCP
- Artificial Intelligence
- Hong Kong
- Asia Pacific
---
