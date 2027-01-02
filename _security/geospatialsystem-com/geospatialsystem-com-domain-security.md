---
api_specs:
- filename: geospatialsystem-com-catalogue-api-openapi.yml
  format: yaml
  label: geospatialsystem-com Catalogue API
  slug: geospatialsystem-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geospatialsystem-com/openapi/geospatialsystem-com-catalogue-api-openapi.yml
- filename: geospatialsystem-com-level-1-pixel-api-openapi.yml
  format: yaml
  label: geospatialsystem-com Level 1 — Pixel API
  slug: geospatialsystem-com-level-1-pixel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geospatialsystem-com/openapi/geospatialsystem-com-level-1-pixel-api-openapi.yml
- filename: geospatialsystem-com-level-2-neighbourhood-api-openapi.yml
  format: yaml
  label: geospatialsystem-com Level 2 — Neighbourhood API
  slug: geospatialsystem-com-level-2-neighbourhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geospatialsystem-com/openapi/geospatialsystem-com-level-2-neighbourhood-api-openapi.yml
- filename: geospatialsystem-com-level-3-area-maps-api-openapi.yml
  format: yaml
  label: geospatialsystem-com Level 3 — Area Maps API
  slug: geospatialsystem-com-level-3-area-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geospatialsystem-com/openapi/geospatialsystem-com-level-3-area-maps-api-openapi.yml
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
  domain: geospatialsystem.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 01:19:26 2027 GMT
  host: geospatialsystem.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 01:19:26 2027 GMT
  host: api.geospatialsystem.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: geospatialsystem-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for geospatialsystem-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: geospatialsystem-com
provider_slug: geospatialsystem-com
slug: geospatialsystem-com-domain-security
source_filename: geospatialsystem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geospatialsystem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:19:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.geospatialsystem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:19:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geospatialsystem.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geospatialsystem-com/security/geospatialsystem-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Geospatial
- Terrain
- Artificial Intelligence
- Location
---
