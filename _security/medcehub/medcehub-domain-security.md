---
api_specs:
- filename: medcehub-conferences-api-openapi.yml
  format: yaml
  label: MedCE Hub Conferences API
  slug: medcehub-conferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-conferences-api-openapi.yml
- filename: medcehub-reference-api-openapi.yml
  format: yaml
  label: MedCE Hub Reference API
  slug: medcehub-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-reference-api-openapi.yml
- filename: medcehub-requirements-api-openapi.yml
  format: yaml
  label: MedCE Hub Requirements API
  slug: medcehub-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medcehub/openapi/medcehub-requirements-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: medcehub.com
  spf: true
hosts:
- cert_expires: Jan 29 21:16:21 2027 GMT
  host: medcehub.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MedCE Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedCE Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MedCE Hub
provider_slug: medcehub
slug: medcehub-domain-security
source_filename: medcehub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medcehub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: medcehub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medcehub/security/medcehub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Education
- Conferences
- Directory
---
