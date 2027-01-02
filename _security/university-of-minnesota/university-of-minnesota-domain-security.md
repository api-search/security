---
api_specs:
- filename: university-of-minnesota-catchment-api-openapi.yml
  format: yaml
  label: University of Minnesota Catchment API
  slug: university-of-minnesota-catchment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-catchment-api-openapi.yml
- filename: university-of-minnesota-dataset-api-openapi.yml
  format: yaml
  label: University of Minnesota Dataset API
  slug: university-of-minnesota-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-dataset-api-openapi.yml
- filename: university-of-minnesota-item-api-openapi.yml
  format: yaml
  label: University of Minnesota Item API
  slug: university-of-minnesota-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-item-api-openapi.yml
- filename: university-of-minnesota-lake-api-openapi.yml
  format: yaml
  label: University of Minnesota Lake API
  slug: university-of-minnesota-lake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-lake-api-openapi.yml
- filename: university-of-minnesota-pedtools-api-openapi.yml
  format: yaml
  label: University of Minnesota Pedtools API
  slug: university-of-minnesota-pedtools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-pedtools-api-openapi.yml
- filename: university-of-minnesota-search-json-api-openapi.yml
  format: yaml
  label: University of Minnesota Search.json API
  slug: university-of-minnesota-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-search-json-api-openapi.yml
- filename: university-of-minnesota-co-p-api-openapi.yml
  format: yaml
  label: University of Minnesota Co P API
  slug: university-of-minnesota-co-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-minnesota/openapi/university-of-minnesota-co-p-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: umn.edu
  mta_sts: true
  mx: 10
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications: []
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 17:58:29 2027 GMT
  host: twin-cities.umn.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: sites.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: integration-boomi.umn.edu
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Minnesota Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Minnesota, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: University of Minnesota
provider_slug: university-of-minnesota
slug: university-of-minnesota-domain-security
source_filename: university-of-minnesota-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twin-cities.umn.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:58:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sites.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: integration-boomi.umn.edu\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: umn.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 10\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: google.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-minnesota/security/university-of-minnesota-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- United States
- Minnesota
- Big Ten
- Land Grant
- Public Research University
- Research Data
- Research Repository
- Open Data
- Geospatial
- Agriculture
- Climate
- Digital Collections
- Identity Federation
- Research Computing
---
