---
api_specs:
- filename: sleekflow-companies-api-openapi.yml
  format: yaml
  label: SleekFlow Companies API
  slug: sleekflow-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-companies-api-openapi.yml
- filename: sleekflow-contacts-api-openapi.yml
  format: yaml
  label: SleekFlow Contacts API
  slug: sleekflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-contacts-api-openapi.yml
- filename: sleekflow-conversations-api-openapi.yml
  format: yaml
  label: SleekFlow Conversations API
  slug: sleekflow-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-conversations-api-openapi.yml
- filename: sleekflow-lists-api-openapi.yml
  format: yaml
  label: SleekFlow Lists API
  slug: sleekflow-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-lists-api-openapi.yml
- filename: sleekflow-messaging-api-openapi.yml
  format: yaml
  label: SleekFlow Messaging API
  slug: sleekflow-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-messaging-api-openapi.yml
- filename: sleekflow-staff-and-teams-api-openapi.yml
  format: yaml
  label: SleekFlow Staff and Teams API
  slug: sleekflow-staff-and-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-staff-and-teams-api-openapi.yml
- filename: sleekflow-webhooks-api-openapi.yml
  format: yaml
  label: SleekFlow Webhooks API
  slug: sleekflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekflow/openapi/sleekflow-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: sleekflow.io
  spf: true
hosts:
- cert_expires: Jan 24 20:11:08 2027 GMT
  host: sleekflow.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 12 22:51:48 2027 GMT
  host: apidoc.sleekflow.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:44:17 2027 GMT
  host: api.sleekflow.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SleekFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SleekFlow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SleekFlow
provider_slug: sleekflow
slug: sleekflow-domain-security
source_filename: sleekflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sleekflow.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:11:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apidoc.sleekflow.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 22:51:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sleekflow.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:44:17 2027 GMT\n  hsts: null\ndomains:\n- domain: sleekflow.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sleekflow/security/sleekflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Omnichannel
- WhatsApp
- Customer Engagement
- Social Commerce
- Automation
---
