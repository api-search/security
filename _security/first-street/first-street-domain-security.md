---
api_specs:
- filename: first-street-enterprise-api-openapi.yml
  format: yaml
  label: First Street Enterprise API
  slug: first-street-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/first-street/openapi/first-street-enterprise-api-openapi.yml
- filename: first-street-maps-api-openapi.yml
  format: yaml
  label: First Street Maps API
  slug: first-street-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/first-street/openapi/first-street-maps-api-openapi.yml
- filename: first-street-graph-ql-api-openapi.yml
  format: yaml
  label: First Street Graph QL API
  slug: first-street-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/first-street/openapi/first-street-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: firststreet.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun 20 05:22:22 2027 GMT
  host: firststreet.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 07:54:39 2027 GMT
  host: docs.firststreet.org
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 20 05:22:22 2027 GMT
  host: api.firststreet.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: First Street Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for First Street, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: First Street
provider_slug: first-street
slug: first-street-domain-security
source_filename: first-street-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firststreet.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 05:22:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.firststreet.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:54:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.firststreet.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 05:22:22 2027 GMT\n  hsts: null\ndomains:\n- domain: firststreet.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/first-street/security/first-street-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Climate
- Risk Management
- Environment
- Modeling
- Geospatial
- Insurance
- Real Estate
- Data
- GraphQL
- Mapping
---
