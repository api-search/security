---
api_specs:
- filename: eventuate-entities-api-openapi.yml
  format: yaml
  label: Eventuate Entities API
  slug: eventuate-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventuate/openapi/eventuate-entities-api-openapi.yml
- filename: eventuate-events-api-openapi.yml
  format: yaml
  label: Eventuate Events API
  slug: eventuate-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventuate/openapi/eventuate-events-api-openapi.yml
- filename: eventuate-subscriptions-api-openapi.yml
  format: yaml
  label: Eventuate Subscriptions API
  slug: eventuate-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventuate/openapi/eventuate-subscriptions-api-openapi.yml
- filename: eventuate-system-api-openapi.yml
  format: yaml
  label: Eventuate System API
  slug: eventuate-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventuate/openapi/eventuate-system-api-openapi.yml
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
  domain: eventuate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 05:32:21 2027 GMT
  host: eventuate.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eventuate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eventuate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Eventuate
provider_slug: eventuate
slug: eventuate-domain-security
source_filename: eventuate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eventuate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 05:32:21 2027 GMT\n  hsts: false\ndomains:\n- domain: eventuate.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eventuate/security/eventuate-domain-security.yml
summary_line: TLSv1.3
tags:
- CQRS
- Distributed Data
- Event Sourcing
- Event-Driven
- Microservices
- Sagas
---
