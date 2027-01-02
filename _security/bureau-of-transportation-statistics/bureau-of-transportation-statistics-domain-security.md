---
api_specs:
- filename: bureau-of-transportation-statistics-metadata-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Metadata API
  slug: bureau-of-transportation-statistics-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-metadata-api-openapi.yml
- filename: bureau-of-transportation-statistics-resource-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Resource API
  slug: bureau-of-transportation-statistics-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-resource-api-openapi.yml
- filename: bureau-of-transportation-statistics-catalog-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Catalog API
  slug: bureau-of-transportation-statistics-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-catalog-api-openapi.yml
- filename: bureau-of-transportation-statistics-collection-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Collection API
  slug: bureau-of-transportation-statistics-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-collection-api-openapi.yml
- filename: bureau-of-transportation-statistics-geoservice-beta-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Geoservice Beta API
  slug: bureau-of-transportation-statistics-geoservice-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-geoservice-beta-api-openapi.yml
- filename: bureau-of-transportation-statistics-ogcitem-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Ogc Item API
  slug: bureau-of-transportation-statistics-ogcitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-ogcitem-api-openapi.yml
- filename: bureau-of-transportation-statistics-ogcitemaggregation-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Ogc Item Aggregation API
  slug: bureau-of-transportation-statistics-ogcitemaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-ogcitemaggregation-api-openapi.yml
- filename: bureau-of-transportation-statistics-ogcroot-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Ogc Root API
  slug: bureau-of-transportation-statistics-ogcroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-ogcroot-api-openapi.yml
- filename: bureau-of-transportation-statistics-ogcrootconformance-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Ogc Root Conformance API
  slug: bureau-of-transportation-statistics-ogcrootconformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-ogcrootconformance-api-openapi.yml
- filename: bureau-of-transportation-statistics-queryable-api-openapi.yml
  format: yaml
  label: Bureau of Transportation Statistics Queryable API
  slug: bureau-of-transportation-statistics-queryable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-transportation-statistics/openapi/bureau-of-transportation-statistics-queryable-api-openapi.yml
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
  domain: bts.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.bts.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 18:59:24 2027 GMT
  host: data.bts.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 15 23:59:59 2027 GMT
  host: www.transtats.bts.gov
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
name: Bureau of Transportation Statistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Transportation Statistics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Transportation Statistics
provider_slug: bureau-of-transportation-statistics
slug: bureau-of-transportation-statistics-domain-security
source_filename: bureau-of-transportation-statistics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: null\n- host: data.bts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  2 18:59:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.transtats.bts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bts.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-transportation-statistics/security/bureau-of-transportation-statistics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Statistics
- Transportation
- Aviation
- Freight
- Open Data
---
