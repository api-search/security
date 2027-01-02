---
api_specs:
- filename: capella-space-collects-api-openapi.yml
  format: yaml
  label: Capella Space Collects API
  slug: capella-space-collects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-collects-api-openapi.yml
- filename: capella-space-keys-api-openapi.yml
  format: yaml
  label: Capella Space Keys API
  slug: capella-space-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-keys-api-openapi.yml
- filename: capella-space-orders-api-openapi.yml
  format: yaml
  label: Capella Space Orders API
  slug: capella-space-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-orders-api-openapi.yml
- filename: capella-space-repeatrequests-api-openapi.yml
  format: yaml
  label: Capella Space RepeatRequests API
  slug: capella-space-repeatrequests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-repeatrequests-api-openapi.yml
- filename: capella-space-tasking-api-openapi.yml
  format: yaml
  label: Capella Space Tasking API
  slug: capella-space-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-tasking-api-openapi.yml
- filename: capella-space-tiles-api-openapi.yml
  format: yaml
  label: Capella Space Tiles API
  slug: capella-space-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capella-space/openapi/capella-space-tiles-api-openapi.yml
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
  domain: capellaspace.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 17:19:06 2027 GMT
  host: www.capellaspace.com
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
- cert_expires: Mar  9 23:03:42 2027 GMT
  host: docs.capellaspace.com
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
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.capellaspace.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Capella Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capella Space, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Capella Space
provider_slug: capella-space
slug: capella-space-domain-security
source_filename: capella-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capellaspace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.capellaspace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:03:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.capellaspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: capellaspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n\
  \  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capella-space/security/capella-space-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Synthetic Aperture Radar
- SAR
- Earth Observation
- Satellite Imagery
- Geospatial
- STAC
- Remote Sensing
- Tasking
- Catalog
- Satellite
---
