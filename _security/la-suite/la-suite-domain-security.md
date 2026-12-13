---
api_specs:
- filename: la-suite-authentication-api-openapi.yml
  format: yaml
  label: La Suite Authentication API
  slug: la-suite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-authentication-api-openapi.yml
- filename: la-suite-items-api-openapi.yml
  format: yaml
  label: La Suite Items API
  slug: la-suite-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-items-api-openapi.yml
- filename: la-suite-metrics-api-openapi.yml
  format: yaml
  label: La Suite Metrics API
  slug: la-suite-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-metrics-api-openapi.yml
- filename: la-suite-rooms-api-openapi.yml
  format: yaml
  label: La Suite Rooms API
  slug: la-suite-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-rooms-api-openapi.yml
- filename: la-suite-users-api-openapi.yml
  format: yaml
  label: La Suite Users API
  slug: la-suite-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: gouv.fr
  spf: true
hosts:
- cert_expires: Feb 12 15:47:39 2027 GMT
  host: lasuite.numerique.gouv.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: La Suite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for La Suite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: La Suite
provider_slug: la-suite
slug: la-suite-domain-security
source_filename: la-suite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lasuite.numerique.gouv.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:47:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gouv.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/la-suite/security/la-suite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Government
- France
- Open Source
- Collaboration
- Video Conferencing
- File Storage
- Productivity
---
