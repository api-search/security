---
api_specs:
- filename: urgentvisa-org-destinations-api-openapi.yml
  format: yaml
  label: UrgentVisa Destinations API
  slug: urgentvisa-org-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-destinations-api-openapi.yml
- filename: urgentvisa-org-extension-api-openapi.yml
  format: yaml
  label: UrgentVisa Extension API
  slug: urgentvisa-org-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-extension-api-openapi.yml
- filename: urgentvisa-org-nationalities-api-openapi.yml
  format: yaml
  label: UrgentVisa Nationalities API
  slug: urgentvisa-org-nationalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-nationalities-api-openapi.yml
- filename: urgentvisa-org-passport-api-openapi.yml
  format: yaml
  label: UrgentVisa Passport API
  slug: urgentvisa-org-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-passport-api-openapi.yml
- filename: urgentvisa-org-visa-api-openapi.yml
  format: yaml
  label: UrgentVisa Visa API
  slug: urgentvisa-org-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urgentvisa-org/openapi/urgentvisa-org-visa-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: urgentvisa.org
  spf: true
hosts:
- cert_expires: Jan 11 18:22:45 2027 GMT
  host: urgentvisa.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UrgentVisa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UrgentVisa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UrgentVisa
provider_slug: urgentvisa-org
slug: urgentvisa-org-domain-security
source_filename: urgentvisa-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urgentvisa.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 18:22:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: urgentvisa.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urgentvisa-org/security/urgentvisa-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Visa
- Emergency
- Platform
---
