---
api_specs:
- filename: university-of-toronto-courses-api-openapi.yml
  format: yaml
  label: University of Toronto Courses API
  slug: university-of-toronto-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-toronto/openapi/university-of-toronto-courses-api-openapi.yml
- filename: university-of-toronto-reference-data-api-openapi.yml
  format: yaml
  label: University of Toronto Reference Data API
  slug: university-of-toronto-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-toronto/openapi/university-of-toronto-reference-data-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: utoronto.ca
  spf: true
hosts:
- cert_expires: Jan 20 02:00:37 2027 GMT
  host: www.utoronto.ca
  hsts: true
  hsts_max_age: 31622400
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 20:03:34 2027 GMT
  host: its.utoronto.ca
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: idpz.utorauth.utoronto.ca
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Toronto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Toronto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Toronto
provider_slug: university-of-toronto
slug: university-of-toronto-domain-security
source_filename: university-of-toronto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.utoronto.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 02:00:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: its.utoronto.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:03:34 2027 GMT\n  hsts: null\n- host: idpz.utorauth.utoronto.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: utoronto.ca\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-toronto/security/university-of-toronto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Canada
- U15
- Research
- Course Catalog
- Identity Federation
- Research Data
- Institutional Repository
- Library
- Public Research University
---
