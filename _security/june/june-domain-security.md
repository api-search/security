---
api_specs:
- filename: june-companies-api-openapi.yml
  format: yaml
  label: June Companies API
  slug: june-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/june/openapi/june-companies-api-openapi.yml
- filename: june-events-api-openapi.yml
  format: yaml
  label: June Events API
  slug: june-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/june/openapi/june-events-api-openapi.yml
- filename: june-users-api-openapi.yml
  format: yaml
  label: June Users API
  slug: june-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/june/openapi/june-users-api-openapi.yml
- filename: june-pageviews-api-openapi.yml
  format: yaml
  label: June Pageviews API
  slug: june-pageviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/june/openapi/june-pageviews-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: june.so
  spf: true
hosts:
- cert_expires: Mar  9 10:55:18 2027 GMT
  host: www.june.so
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 13 10:26:58 2027 GMT
  host: help.june.so
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: api.june.so
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: June Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for June, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: June
provider_slug: june
slug: june-domain-security
source_filename: june-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.june.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:55:18 2027 GMT\n  hsts: false\n- host: help.june.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 10:26:58 2027 GMT\n  hsts: null\n- host: api.june.so\n  https: false\ndomains:\n- domain: june.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/june/security/june-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Product Analytics
- B2B SaaS
- Event Tracking
- Segment Compatible
- Retention
- Feature Adoption
- Activation
---
