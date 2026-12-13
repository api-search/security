---
api_specs:
- filename: scadenzario-app-deadlines-api-openapi.yml
  format: yaml
  label: Scadenzario Deadlines API
  slug: scadenzario-app-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-deadlines-api-openapi.yml
- filename: scadenzario-app-labels-api-openapi.yml
  format: yaml
  label: Scadenzario Labels API
  slug: scadenzario-app-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-labels-api-openapi.yml
- filename: scadenzario-app-me-api-openapi.yml
  format: yaml
  label: Scadenzario Me API
  slug: scadenzario-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-me-api-openapi.yml
- filename: scadenzario-app-summary-api-openapi.yml
  format: yaml
  label: Scadenzario Summary API
  slug: scadenzario-app-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-summary-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scadenzario.app
  spf: true
hosts:
- cert_expires: Feb  6 13:52:04 2027 GMT
  host: scadenzario.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scadenzario Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scadenzario, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scadenzario
provider_slug: scadenzario-app
slug: scadenzario-app-domain-security
source_filename: scadenzario-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scadenzario.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:52:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scadenzario.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scadenzario-app/security/scadenzario-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
