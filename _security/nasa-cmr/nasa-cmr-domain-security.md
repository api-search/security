---
api_specs:
- filename: nasa-cmr-capabilities-api-openapi.yml
  format: yaml
  label: NASA CMR Capabilities API
  slug: nasa-cmr-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-cmr/openapi/nasa-cmr-capabilities-api-openapi.yml
- filename: nasa-cmr-collections-api-openapi.yml
  format: yaml
  label: NASA CMR Collections API
  slug: nasa-cmr-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-cmr/openapi/nasa-cmr-collections-api-openapi.yml
- filename: nasa-cmr-data-api-openapi.yml
  format: yaml
  label: NASA CMR Data API
  slug: nasa-cmr-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-cmr/openapi/nasa-cmr-data-api-openapi.yml
- filename: nasa-cmr-stac-api-openapi.yml
  format: yaml
  label: NASA CMR STAC API
  slug: nasa-cmr-stac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasa-cmr/openapi/nasa-cmr-stac-api-openapi.yml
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
  domain: nasa.gov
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
  - docusign
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Jun 14 02:24:28 2027 GMT
  host: www.earthdata.nasa.gov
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
- cert_expires: May  9 23:59:59 2027 GMT
  host: cmr.earthdata.nasa.gov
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
- cert_expires: May 22 12:53:37 2027 GMT
  host: graphql.earthdata.nasa.gov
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NASA CMR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NASA CMR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NASA CMR
provider_slug: nasa-cmr
slug: nasa-cmr-domain-security
source_filename: nasa-cmr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.earthdata.nasa.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 02:24:28 2027 GMT\n  hsts: null\n- host: cmr.earthdata.nasa.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: graphql.earthdata.nasa.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 12:53:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nasa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nasa-cmr/security/nasa-cmr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- NASA
- Earth Science
- Satellite Data
- Remote Sensing
- Geospatial
- Open Data
- Metadata
- Collection
- Granules
---
