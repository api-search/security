---
api_specs:
- filename: hydrosat-catalog-api-openapi.yml
  format: yaml
  label: Hydrosat Catalog API
  slug: hydrosat-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrosat/openapi/hydrosat-catalog-api-openapi.yml
- filename: hydrosat-collections-api-openapi.yml
  format: yaml
  label: Hydrosat Collections API
  slug: hydrosat-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrosat/openapi/hydrosat-collections-api-openapi.yml
- filename: hydrosat-items-api-openapi.yml
  format: yaml
  label: Hydrosat Items API
  slug: hydrosat-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrosat/openapi/hydrosat-items-api-openapi.yml
- filename: hydrosat-queryables-api-openapi.yml
  format: yaml
  label: Hydrosat Queryables API
  slug: hydrosat-queryables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrosat/openapi/hydrosat-queryables-api-openapi.yml
- filename: hydrosat-search-api-openapi.yml
  format: yaml
  label: Hydrosat Search API
  slug: hydrosat-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrosat/openapi/hydrosat-search-api-openapi.yml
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
  domain: hydrosat.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 26 12:25:20 2027 GMT
  host: hydrosat.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 14:05:49 2027 GMT
  host: satdocs.hydrosat.com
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
- cert_expires: May 12 23:59:59 2027 GMT
  host: stac.hydrosat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hydrosat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hydrosat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hydrosat
provider_slug: hydrosat
slug: hydrosat-domain-security
source_filename: hydrosat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydrosat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:25:20 2027 GMT\n  hsts: false\n- host: satdocs.hydrosat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:05:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stac.hydrosat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hydrosat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydrosat/security/hydrosat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Satellite Imagery
- Thermal Infrared
- Geospatial
- Earth Observation
- Remote Sensing
- STAC
- Agriculture
- Water Management
- Data
---
