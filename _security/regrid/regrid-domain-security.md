---
api_specs:
- filename: regrid-metadata-api-openapi.yml
  format: yaml
  label: Regrid Metadata API
  slug: regrid-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regrid/openapi/regrid-metadata-api-openapi.yml
- filename: regrid-parcel-query-api-openapi.yml
  format: yaml
  label: Regrid Parcel Query API
  slug: regrid-parcel-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regrid/openapi/regrid-parcel-query-api-openapi.yml
- filename: regrid-parcel-search-api-openapi.yml
  format: yaml
  label: Regrid Parcel Search API
  slug: regrid-parcel-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regrid/openapi/regrid-parcel-search-api-openapi.yml
- filename: regrid-schemas-api-openapi.yml
  format: yaml
  label: Regrid Schemas API
  slug: regrid-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regrid/openapi/regrid-schemas-api-openapi.yml
- filename: regrid-typeahead-api-openapi.yml
  format: yaml
  label: Regrid Typeahead API
  slug: regrid-typeahead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regrid/openapi/regrid-typeahead-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: regrid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Feb 23 21:04:50 2027 GMT
  host: regrid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 22:53:18 2027 GMT
  host: app.regrid.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Regrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regrid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Regrid
provider_slug: regrid
slug: regrid-domain-security
source_filename: regrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regrid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:04:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.regrid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:53:18 2027 GMT\n  hsts: false\ndomains:\n- domain: regrid.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regrid/security/regrid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Land Data
- Property Data
- GeoJSON
- Real Estate
- Zoning
- Ownership
- Geospatial
- Mapping
- Tiles
- Land Parcels
---
