---
api_specs:
- filename: fcc-am-pattern-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Am Pattern API
  slug: fcc-am-pattern-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-am-pattern-api-openapi.yml
- filename: fcc-antenna-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Antenna API
  slug: fcc-antenna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-antenna-api-openapi.yml
- filename: fcc-area-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Area API
  slug: fcc-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-area-api-openapi.yml
- filename: fcc-block-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Block API
  slug: fcc-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-block-api-openapi.yml
- filename: fcc-coordinate-conversion-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Coordinate Conversion API
  slug: fcc-coordinate-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-coordinate-conversion-api-openapi.yml
- filename: fcc-coverage-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Coverage API
  slug: fcc-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-coverage-api-openapi.yml
- filename: fcc-distance-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Distance API
  slug: fcc-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-distance-api-openapi.yml
- filename: fcc-elevation-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Elevation API
  slug: fcc-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-elevation-api-openapi.yml
- filename: fcc-entity-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Entity API
  slug: fcc-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-entity-api-openapi.yml
- filename: fcc-haat-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Haat API
  slug: fcc-haat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-haat-api-openapi.yml
- filename: fcc-profile-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Profile API
  slug: fcc-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-profile-api-openapi.yml
- filename: fcc-projection-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Projection API
  slug: fcc-projection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-projection-api-openapi.yml
- filename: fcc-datasets-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Datasets API
  slug: fcc-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-datasets-api-openapi.yml
- filename: fcc-filings-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Filings API
  slug: fcc-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-filings-api-openapi.yml
- filename: fcc-pirate-radio-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Pirate Radio API
  slug: fcc-pirate-radio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-pirate-radio-api-openapi.yml
- filename: fcc-proceedings-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Proceedings API
  slug: fcc-proceedings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-proceedings-api-openapi.yml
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
  domain: fcc.gov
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
  - google
  - openai
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.fcc.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:28:44 2027 GMT
  host: data.fcc.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: ecfs.fcc.gov
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FCC (Federal Communications Commission) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FCC (Federal Communications Commission), probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FCC (Federal Communications Commission)
provider_slug: fcc
slug: fcc-domain-security
source_filename: fcc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fcc.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\n- host: data.fcc.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:28:44 2027 GMT\n  hsts: null\n- host: ecfs.fcc.gov\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fcc.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fcc/security/fcc-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Federal Government
- Telecommunications
- Radio
- Broadband
- Spectrum
- Licensing
- Regulatory
---
