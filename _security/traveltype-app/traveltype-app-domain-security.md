---
api_specs:
- filename: traveltype-app-public-api-openapi.yml
  format: yaml
  label: TravelType Public API
  slug: traveltype-app-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveltype-app/openapi/traveltype-app-public-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: traveltype.app
  spf: true
hosts:
- cert_expires: Feb  2 17:49:26 2027 GMT
  host: traveltype.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TravelType Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelType, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TravelType
provider_slug: traveltype-app
slug: traveltype-app-domain-security
source_filename: traveltype-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traveltype.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:49:26 2027 GMT\n  hsts: false\ndomains:\n- domain: traveltype.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traveltype-app/security/traveltype-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Travel
- Data
- Open Data
---
