---
api_specs:
- filename: fabrica-land-change-of-ownership-api-openapi.yml
  format: yaml
  label: fabrica-land Change Of Ownership API
  slug: fabrica-land-change-of-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-change-of-ownership-api-openapi.yml
- filename: fabrica-land-document-api-openapi.yml
  format: yaml
  label: fabrica-land Document API
  slug: fabrica-land-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-document-api-openapi.yml
- filename: fabrica-land-media-api-openapi.yml
  format: yaml
  label: fabrica-land Media API
  slug: fabrica-land-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-media-api-openapi.yml
- filename: fabrica-land-metadata-api-openapi.yml
  format: yaml
  label: fabrica-land Metadata API
  slug: fabrica-land-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-metadata-api-openapi.yml
- filename: fabrica-land-off-ramp-api-openapi.yml
  format: yaml
  label: fabrica-land Off Ramp API
  slug: fabrica-land-off-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-off-ramp-api-openapi.yml
- filename: fabrica-land-on-ramp-api-openapi.yml
  format: yaml
  label: fabrica-land On Ramp API
  slug: fabrica-land-on-ramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-on-ramp-api-openapi.yml
- filename: fabrica-land-pool-lending-api-openapi.yml
  format: yaml
  label: fabrica-land Pool Lending API
  slug: fabrica-land-pool-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-pool-lending-api-openapi.yml
- filename: fabrica-land-proof-of-ownership-api-openapi.yml
  format: yaml
  label: fabrica-land Proof Of Ownership API
  slug: fabrica-land-proof-of-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-proof-of-ownership-api-openapi.yml
- filename: fabrica-land-regrid-api-openapi.yml
  format: yaml
  label: fabrica-land Regrid API
  slug: fabrica-land-regrid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-regrid-api-openapi.yml
- filename: fabrica-land-syndication-api-openapi.yml
  format: yaml
  label: fabrica-land Syndication API
  slug: fabrica-land-syndication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-syndication-api-openapi.yml
- filename: fabrica-land-terrain-project-api-openapi.yml
  format: yaml
  label: fabrica-land Terrain Project API
  slug: fabrica-land-terrain-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-terrain-project-api-openapi.yml
- filename: fabrica-land-token-api-openapi.yml
  format: yaml
  label: fabrica-land Token API
  slug: fabrica-land-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-token-api-openapi.yml
- filename: fabrica-land-valuation-api-openapi.yml
  format: yaml
  label: fabrica-land Valuation API
  slug: fabrica-land-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabrica-land/openapi/fabrica-land-valuation-api-openapi.yml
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
  domain: fabrica.land
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 17:59:21 2027 GMT
  host: fabrica.land
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 04:29:48 2027 GMT
  host: docs.fabrica.land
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
- cert_expires: Jan 26 04:48:43 2027 GMT
  host: api.fabrica.land
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: fabrica-land Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fabrica-land, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: fabrica-land
provider_slug: fabrica-land
slug: fabrica-land-domain-security
source_filename: fabrica-land-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fabrica.land\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:59:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.fabrica.land\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:29:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fabrica.land\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 04:48:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fabrica.land\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fabrica-land/security/fabrica-land-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Real Estate
- Blockchain
- Marketplace
- Fintech
---
