---
api_specs:
- filename: digitalcarbon-ping-api-openapi.yml
  format: yaml
  label: DigitalCarbon Ping API
  slug: digitalcarbon-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-ping-api-openapi.yml
- filename: digitalcarbon-v0-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V0 Beta API
  slug: digitalcarbon-v0-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v0-beta-api-openapi.yml
- filename: digitalcarbon-v1-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V1 Beta API
  slug: digitalcarbon-v1-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v1-beta-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: digitalcarbon.ai
  spf: true
hosts:
- cert_expires: Jan 25 14:05:08 2027 GMT
  host: www.digitalcarbon.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DigitalCarbon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DigitalCarbon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DigitalCarbon
provider_slug: digitalcarbon
slug: digitalcarbon-domain-security
source_filename: digitalcarbon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.digitalcarbon.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:05:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: digitalcarbon.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digitalcarbon/security/digitalcarbon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaussian Splatting
- 3D
- Artificial Intelligence
- Video Generation
- Computer Vision
- Digital Twins
---
