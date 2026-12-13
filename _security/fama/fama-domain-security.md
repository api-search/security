---
api_specs:
- filename: fama-public-endpoints-api-openapi.yml
  format: yaml
  label: Fama Public Endpoints API
  slug: fama-public-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fama/openapi/fama-public-endpoints-api-openapi.yml
- filename: fama-publicapi-api-openapi.yml
  format: yaml
  label: Fama Public API
  slug: fama-publicapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fama/openapi/fama-publicapi-api-openapi.yml
- filename: fama-report-api-openapi.yml
  format: yaml
  label: Fama Report API
  slug: fama-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fama/openapi/fama-report-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: fama.io
  spf: true
hosts:
- cert_expires: Feb 10 22:23:03 2027 GMT
  host: fama.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  9 08:18:08 2027 GMT
  host: developer.fama.io
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: public-api.fama.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fama, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fama
provider_slug: fama
slug: fama-domain-security
source_filename: fama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fama.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:23:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.fama.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:18:08 2027 GMT\n  hsts: null\n- host: public-api.fama.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fama.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fama/security/fama-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Employment Screening
- Background Checks
- Human Resources
- Social Media
- Risk Management
- Compliance
- Artificial Intelligence
---
