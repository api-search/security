---
api_specs:
- filename: brown-collections-api-openapi.yml
  format: yaml
  label: Brown University Collections API
  slug: brown-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-collections-api-openapi.yml
- filename: brown-discovery-api-openapi.yml
  format: yaml
  label: Brown University Discovery API
  slug: brown-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-discovery-api-openapi.yml
- filename: brown-iiif-image-api-openapi.yml
  format: yaml
  label: Brown University IIIF Image API
  slug: brown-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-iiif-image-api-openapi.yml
- filename: brown-iiif-presentation-api-openapi.yml
  format: yaml
  label: Brown University IIIF Presentation API
  slug: brown-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-iiif-presentation-api-openapi.yml
- filename: brown-items-api-openapi.yml
  format: yaml
  label: Brown University Items API
  slug: brown-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-items-api-openapi.yml
- filename: brown-search-api-openapi.yml
  format: yaml
  label: Brown University Search API
  slug: brown-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brown/openapi/brown-search-api-openapi.yml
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
  domain: brown.edu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - github
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 21 22:21:13 2027 GMT
  host: www.brown.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 14:16:26 2027 GMT
  host: ithelp.brown.edu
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
- cert_expires: Jun 19 14:37:35 2027 GMT
  host: sso.brown.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brown University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brown University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Brown University
provider_slug: brown
slug: brown-domain-security
source_filename: brown-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brown.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:21:13 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: ithelp.brown.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:16:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sso.brown.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 14:37:35 2027 GMT\n  hsts: null\ndomains:\n- domain: brown.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n\
  \  - github\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brown/security/brown-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- United States
- Ivy League
- Research
- Research Repository
- Digital Repository
- Library
- IIIF
- Identity Federation
- Course Catalog
- Research Computing
---
