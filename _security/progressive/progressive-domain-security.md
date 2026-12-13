---
api_specs:
- filename: progressive-certificates-api-openapi.yml
  format: yaml
  label: Progressive Certificates API
  slug: progressive-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progressive/openapi/progressive-certificates-api-openapi.yml
- filename: progressive-drivers-api-openapi.yml
  format: yaml
  label: Progressive Drivers API
  slug: progressive-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progressive/openapi/progressive-drivers-api-openapi.yml
- filename: progressive-policies-api-openapi.yml
  format: yaml
  label: Progressive Policies API
  slug: progressive-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progressive/openapi/progressive-policies-api-openapi.yml
- filename: progressive-quotes-api-openapi.yml
  format: yaml
  label: Progressive Quotes API
  slug: progressive-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progressive/openapi/progressive-quotes-api-openapi.yml
- filename: progressive-vehicles-api-openapi.yml
  format: yaml
  label: Progressive Vehicles API
  slug: progressive-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progressive/openapi/progressive-vehicles-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: progressive.com
  spf: true
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: developer.progressive.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.progressive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.progressive.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Progressive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Progressive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Progressive
provider_slug: progressive
slug: progressive-domain-security
source_filename: progressive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.progressive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.progressive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.progressive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: progressive.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/progressive/security/progressive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Auto Insurance
- Commercial Insurance
- Embedded Insurance
- Insurance
- Quoting
- Fortune 500
- Property and Casualty
---
