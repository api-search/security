---
api_specs:
- filename: cornell-library-catalog-api-openapi.yml
  format: yaml
  label: Cornell University Library Catalog Search API
  slug: library-catalog
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-library-catalog-api-openapi.yml
- filename: cornell-cugir-api-openapi.yml
  format: yaml
  label: Cornell University Cugir API
  slug: cornell-cugir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-cugir-api-openapi.yml
- filename: cornell-config-api-openapi.yml
  format: yaml
  label: Cornell University Config API
  slug: cornell-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-config-api-openapi.yml
- filename: cornell-search-api-openapi.yml
  format: yaml
  label: Cornell University Search API
  slug: cornell-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-search-api-openapi.yml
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
  domain: cornell.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - facebook
  - google
  - notion
  - openai
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: www.cornell.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 21:44:23 2027 GMT
  host: www.library.cornell.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 02:51:09 2027 GMT
  host: catalog.library.cornell.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cornell University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cornell University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cornell University
provider_slug: cornell
slug: cornell-domain-security
source_filename: cornell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cornell.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.library.cornell.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: catalog.library.cornell.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 29 02:51:09 2027 GMT\n  hsts: false\ndomains:\n- domain: cornell.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cornell/security/cornell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Ivy League
- United States
- Course Catalog
- Library
- Research Data
- Geospatial
- Identity Federation
---
