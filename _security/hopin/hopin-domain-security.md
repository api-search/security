---
api_specs:
- filename: hopin-bank-questions-api-openapi.yml
  format: yaml
  label: RingCentral Events Bank Questions API
  slug: hopin-bank-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-bank-questions-api-openapi.yml
- filename: hopin-booths-api-openapi.yml
  format: yaml
  label: RingCentral Events Booths API
  slug: hopin-booths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-booths-api-openapi.yml
- filename: hopin-data-subscriptions-api-openapi.yml
  format: yaml
  label: RingCentral Events Data Subscriptions API
  slug: hopin-data-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-data-subscriptions-api-openapi.yml
- filename: hopin-events-api-openapi.yml
  format: yaml
  label: RingCentral Events API
  slug: hopin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-events-api-openapi.yml
- filename: hopin-health-api-openapi.yml
  format: yaml
  label: RingCentral Events Health API
  slug: hopin-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-health-api-openapi.yml
- filename: hopin-magic-links-api-openapi.yml
  format: yaml
  label: RingCentral Events Magic Links API
  slug: hopin-magic-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-magic-links-api-openapi.yml
- filename: hopin-organizations-api-openapi.yml
  format: yaml
  label: RingCentral Events Organizations API
  slug: hopin-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-organizations-api-openapi.yml
- filename: hopin-registrations-api-openapi.yml
  format: yaml
  label: RingCentral Events Registrations API
  slug: hopin-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-registrations-api-openapi.yml
- filename: hopin-reports-api-openapi.yml
  format: yaml
  label: RingCentral Events Reports API
  slug: hopin-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-reports-api-openapi.yml
- filename: hopin-schedule-items-api-openapi.yml
  format: yaml
  label: RingCentral Events Schedule Items API
  slug: hopin-schedule-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-schedule-items-api-openapi.yml
- filename: hopin-sessions-api-openapi.yml
  format: yaml
  label: RingCentral Events Sessions API
  slug: hopin-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-sessions-api-openapi.yml
- filename: hopin-stages-api-openapi.yml
  format: yaml
  label: RingCentral Events Stages API
  slug: hopin-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-stages-api-openapi.yml
- filename: hopin-templates-api-openapi.yml
  format: yaml
  label: RingCentral Events Templates API
  slug: hopin-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-templates-api-openapi.yml
- filename: hopin-tickets-api-openapi.yml
  format: yaml
  label: RingCentral Events Tickets API
  slug: hopin-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin/openapi/hopin-tickets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ringcentral.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: www.ringcentral.com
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
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: developer.events.ringcentral.com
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
- cert_expires: Feb 13 17:07:04 2027 GMT
  host: api.events.ringcentral.com
  hsts: true
  hsts_max_age: 63072000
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
name: RingCentral Events Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RingCentral Events, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RingCentral Events
provider_slug: hopin
slug: hopin-domain-security
source_filename: hopin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ringcentral.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: false\n- host: developer.events.ringcentral.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.events.ringcentral.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:07:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ringcentral.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hopin/security/hopin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event
- Virtual Events
- Hybrid Events
- Webinars
- Event Management
- Registration
- Sessions
- Networking
---
