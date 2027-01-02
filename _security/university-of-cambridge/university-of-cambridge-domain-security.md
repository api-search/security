---
api_specs:
- filename: university-of-cambridge-group-api-openapi.yml
  format: yaml
  label: University of Cambridge Group API
  slug: university-of-cambridge-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-group-api-openapi.yml
- filename: university-of-cambridge-ibis-api-openapi.yml
  format: yaml
  label: University of Cambridge Ibis API
  slug: university-of-cambridge-ibis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-ibis-api-openapi.yml
- filename: university-of-cambridge-institution-api-openapi.yml
  format: yaml
  label: University of Cambridge Institution API
  slug: university-of-cambridge-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-institution-api-openapi.yml
- filename: university-of-cambridge-person-api-openapi.yml
  format: yaml
  label: University of Cambridge Person API
  slug: university-of-cambridge-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-person-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cam.ac.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Feb 22 07:37:15 2027 GMT
  host: www.cam.ac.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 19:36:49 2027 GMT
  host: docs.raven.cam.ac.uk
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 10 08:50:28 2027 GMT
  host: developer.api.apps.cam.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Cambridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Cambridge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: University of Cambridge
provider_slug: university-of-cambridge
slug: university-of-cambridge-domain-security
source_filename: university-of-cambridge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cam.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:37:15 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.raven.cam.ac.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:36:49 2027 GMT\n  hsts: false\n- host: developer.api.apps.cam.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 08:50:28 2027 GMT\n  hsts: null\ndomains:\n- domain: cam.ac.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-cambridge/security/university-of-cambridge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Research
- United Kingdom
- Russell Group
- Identity
- Identity Federation
- Research Data
- Open Access
- Research Repository
- Library
- Digital Collections
- Developer Tools
---
