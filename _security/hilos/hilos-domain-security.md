---
api_specs:
- filename: hilos-contact-api-openapi.yml
  format: yaml
  label: Hilos Contact API
  slug: hilos-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-contact-api-openapi.yml
- filename: hilos-conversation-api-openapi.yml
  format: yaml
  label: Hilos Conversation API
  slug: hilos-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-conversation-api-openapi.yml
- filename: hilos-flow-execution-api-openapi.yml
  format: yaml
  label: Hilos Flow Execution API
  slug: hilos-flow-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-flow-execution-api-openapi.yml
- filename: hilos-flow-execution-contact-api-openapi.yml
  format: yaml
  label: Hilos Flow Execution Contact API
  slug: hilos-flow-execution-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-flow-execution-contact-api-openapi.yml
- filename: hilos-user-api-openapi.yml
  format: yaml
  label: Hilos User API
  slug: hilos-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-user-api-openapi.yml
- filename: hilos-whats-app-api-openapi.yml
  format: yaml
  label: Hilos Whats App API
  slug: hilos-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hilos/openapi/hilos-whats-app-api-openapi.yml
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
  domain: hilos.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Mar  7 03:11:07 2027 GMT
  host: hilos.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 03:11:07 2027 GMT
  host: api.hilos.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hilos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hilos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hilos
provider_slug: hilos
slug: hilos-domain-security
source_filename: hilos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hilos.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:11:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hilos.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:11:07 2027 GMT\n  hsts: null\ndomains:\n- domain: hilos.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hilos/security/hilos-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- WhatsApp
- Messaging
- Automation
- CRM
- Conversational Commerce
- Chatbots
- Customer Engagement
- Marketing
- A2A
---
