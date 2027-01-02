---
api_specs:
- filename: texas-a-m-university-dining-api-openapi.yml
  format: yaml
  label: Texas A&M University Dining API
  slug: texas-a-m-university-dining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-a-m-university/openapi/texas-a-m-university-dining-api-openapi.yml
- filename: texas-a-m-university-federation-api-openapi.yml
  format: yaml
  label: Texas A&M University Federation API
  slug: texas-a-m-university-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-a-m-university/openapi/texas-a-m-university-federation-api-openapi.yml
- filename: texas-a-m-university-geocoding-api-openapi.yml
  format: yaml
  label: Texas A&M University Geocoding API
  slug: texas-a-m-university-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-a-m-university/openapi/texas-a-m-university-geocoding-api-openapi.yml
- filename: texas-a-m-university-micromobility-api-openapi.yml
  format: yaml
  label: Texas A&M University Micromobility API
  slug: texas-a-m-university-micromobility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-a-m-university/openapi/texas-a-m-university-micromobility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tamu.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 31 13:29:34 2027 GMT
  host: www.tamu.edu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: gis.it.tamu.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 12:08:42 2027 GMT
  host: oaktrust.library.tamu.edu
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Texas A&M University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Texas A&M University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Texas A&M University
provider_slug: texas-a-m-university
slug: texas-a-m-university-domain-security
source_filename: texas-a-m-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tamu.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 13:29:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gis.it.tamu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: false\n- host: oaktrust.library.tamu.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:08:42 2027 GMT\n  hsts: null\ndomains:\n- domain: tamu.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/texas-a-m-university/security/texas-a-m-university-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- United States
- Texas
- Public Research University
- Land Grant
- Research
- Research Data
- Research Repository
- Identity Federation
- Geospatial
- Geocoding
- Open Data
- Library
- Course Catalog
- Campus Life
- Research Computing
---
