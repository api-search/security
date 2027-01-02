---
api_specs:
- filename: national-university-of-colombia-oai-pmh-api-openapi.yml
  format: yaml
  label: National University of Colombia OAI-PMH API
  slug: national-university-of-colombia-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-oai-pmh-api-openapi.yml
- filename: national-university-of-colombia-rest-core-api-openapi.yml
  format: yaml
  label: National University of Colombia REST - Core API
  slug: national-university-of-colombia-rest-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-rest-core-api-openapi.yml
- filename: national-university-of-colombia-rest-discover-api-openapi.yml
  format: yaml
  label: National University of Colombia REST - Discover API
  slug: national-university-of-colombia-rest-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-university-of-colombia/openapi/national-university-of-colombia-rest-discover-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unal.edu.co
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: unal.edu.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 22 03:15:09 2027 GMT
  host: repositorio.unal.edu.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: revistas.unal.edu.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National University of Colombia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National University of Colombia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: National University of Colombia
provider_slug: national-university-of-colombia
slug: national-university-of-colombia-domain-security
source_filename: national-university-of-colombia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unal.edu.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\n- host: repositorio.unal.edu.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 03:15:09 2027 GMT\n  hsts: false\n- host: revistas.unal.edu.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unal.edu.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-university-of-colombia/security/national-university-of-colombia-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Colombia
- Latin America
- Open Data
- Institutional Repository
- Research Data
- Scholarly Publishing
- Library
- OAI-PMH
---
