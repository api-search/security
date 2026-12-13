---
api_specs:
- filename: apten-calls-api-openapi.yml
  format: yaml
  label: Apten Calls API
  slug: apten-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-calls-api-openapi.yml
- filename: apten-dnc-api-openapi.yml
  format: yaml
  label: Apten Dnc API
  slug: apten-dnc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-dnc-api-openapi.yml
- filename: apten-events-api-openapi.yml
  format: yaml
  label: Apten Events API
  slug: apten-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-events-api-openapi.yml
- filename: apten-leads-api-openapi.yml
  format: yaml
  label: Apten Leads API
  slug: apten-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-leads-api-openapi.yml
- filename: apten-tags-api-openapi.yml
  format: yaml
  label: Apten Tags API
  slug: apten-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-tags-api-openapi.yml
- filename: apten-usage-api-openapi.yml
  format: yaml
  label: Apten Usage API
  slug: apten-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-usage-api-openapi.yml
- filename: apten-webchat-api-openapi.yml
  format: yaml
  label: Apten Webchat API
  slug: apten-webchat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-webchat-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apten.ai
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: attent.app
  spf: true
hosts:
- cert_expires: Jan  7 19:40:08 2027 GMT
  host: www.apten.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 10:42:02 2027 GMT
  host: docs.apten.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.attent.app
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apten, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apten, Inc., probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apten, Inc.
provider_slug: apten
slug: apten-domain-security
source_filename: apten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apten.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 19:40:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.apten.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.attent.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apten.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: attent.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apten/security/apten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Lead Management
- Sales Automation
- SMS
- Voice
- Web Chat
- CRM Integration
- Student Admissions
- Webhook
- Company
---
