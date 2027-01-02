---
api_specs:
- filename: united-states-army-corps-of-engineers-basins-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Basins API
  slug: united-states-army-corps-of-engineers-basins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-basins-api-openapi.yml
- filename: united-states-army-corps-of-engineers-catalog-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Catalog API
  slug: united-states-army-corps-of-engineers-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-catalog-api-openapi.yml
- filename: united-states-army-corps-of-engineers-forecasts-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Forecasts API
  slug: united-states-army-corps-of-engineers-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-forecasts-api-openapi.yml
- filename: united-states-army-corps-of-engineers-levels-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Levels API
  slug: united-states-army-corps-of-engineers-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-levels-api-openapi.yml
- filename: united-states-army-corps-of-engineers-locations-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Locations API
  slug: united-states-army-corps-of-engineers-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-locations-api-openapi.yml
- filename: united-states-army-corps-of-engineers-parameters-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Parameters API
  slug: united-states-army-corps-of-engineers-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-parameters-api-openapi.yml
- filename: united-states-army-corps-of-engineers-projects-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Projects API
  slug: united-states-army-corps-of-engineers-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-projects-api-openapi.yml
- filename: united-states-army-corps-of-engineers-ratings-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Ratings API
  slug: united-states-army-corps-of-engineers-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-ratings-api-openapi.yml
- filename: united-states-army-corps-of-engineers-time-series-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Time Series API
  slug: united-states-army-corps-of-engineers-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-time-series-api-openapi.yml
- filename: united-states-army-corps-of-engineers-version-api-openapi.yml
  format: yaml
  label: United States Army Corps of Engineers Version API
  slug: united-states-army-corps-of-engineers-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-army-corps-of-engineers/openapi/united-states-army-corps-of-engineers-version-api-openapi.yml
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
  domain: army.mil
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
hosts:
- cert_expires: Mar 10 18:12:36 2027 GMT
  host: www.usace.army.mil
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 19:17:48 2027 GMT
  host: cwms-data.usace.army.mil
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 19:17:16 2027 GMT
  host: water.usace.army.mil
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
name: United States Army Corps of Engineers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United States Army Corps of Engineers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: United States Army Corps of Engineers
provider_slug: united-states-army-corps-of-engineers
slug: united-states-army-corps-of-engineers-domain-security
source_filename: united-states-army-corps-of-engineers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usace.army.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:12:36 2027 GMT\n  hsts: null\n- host: cwms-data.usace.army.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:17:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: water.usace.army.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:17:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: army.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-states-army-corps-of-engineers/security/united-states-army-corps-of-engineers-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Engineering
- Federal Government
- Water Resources
- Hydrology
- Civil Engineering
---
