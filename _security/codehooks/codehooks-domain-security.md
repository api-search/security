---
api_specs:
- filename: codehooks-events-asyncapi.yml
  format: yaml
  label: Codehooks Events (AsyncAPI)
  slug: codehooks-events
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/codehooks/asyncapi/codehooks-events-asyncapi.yml
- filename: codehooks-documents-api-openapi.yml
  format: yaml
  label: Codehooks Documents API
  slug: codehooks-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codehooks/openapi/codehooks-documents-api-openapi.yml
- filename: codehooks-key-value-store-api-openapi.yml
  format: yaml
  label: Codehooks Key-Value Store API
  slug: codehooks-key-value-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codehooks/openapi/codehooks-key-value-store-api-openapi.yml
- filename: codehooks-queue-api-openapi.yml
  format: yaml
  label: Codehooks Queue API
  slug: codehooks-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codehooks/openapi/codehooks-queue-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codehooks.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 22:21:15 2027 GMT
  host: codehooks.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Codehooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codehooks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Codehooks
provider_slug: codehooks
slug: codehooks-domain-security
source_filename: codehooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codehooks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:21:15 2027 GMT\n  hsts: false\ndomains:\n- domain: codehooks.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codehooks/security/codehooks-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Backend
- Database
- Event
- Hooks
- JavaScript
- NoSQL
- Queues
- Serverless
- Webhook
- Workers
- Workflows
---
