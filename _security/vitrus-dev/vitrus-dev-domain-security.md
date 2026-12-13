---
api_specs:
- filename: vitrus-dev-account-api-openapi.yml
  format: yaml
  label: Vitrus Account API
  slug: vitrus-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-account-api-openapi.yml
- filename: vitrus-dev-analytics-api-openapi.yml
  format: yaml
  label: Vitrus Analytics API
  slug: vitrus-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-analytics-api-openapi.yml
- filename: vitrus-dev-ingest-api-openapi.yml
  format: yaml
  label: Vitrus Ingest API
  slug: vitrus-dev-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-ingest-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vitrus.dev
  spf: false
hosts:
- cert_expires: Jan  2 17:56:30 2027 GMT
  host: vitrus.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitrus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitrus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Vitrus
provider_slug: vitrus-dev
slug: vitrus-dev-domain-security
source_filename: vitrus-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitrus.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 17:56:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vitrus.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitrus-dev/security/vitrus-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Analytics
- Open Source
- Mobile
- Web
- Artificial Intelligence
---
