---
api_specs:
- filename: bureau-of-land-management-catalog-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Catalog API
  slug: bureau-of-land-management-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-catalog-api-openapi.yml
- filename: bureau-of-land-management-collection-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Collection API
  slug: bureau-of-land-management-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-collection-api-openapi.yml
- filename: bureau-of-land-management-geoservice-beta-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Geoservice Beta API
  slug: bureau-of-land-management-geoservice-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-geoservice-beta-api-openapi.yml
- filename: bureau-of-land-management-ogcitem-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Ogc Item API
  slug: bureau-of-land-management-ogcitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-ogcitem-api-openapi.yml
- filename: bureau-of-land-management-ogcitemaggregation-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Ogc Item Aggregation API
  slug: bureau-of-land-management-ogcitemaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-ogcitemaggregation-api-openapi.yml
- filename: bureau-of-land-management-ogcroot-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Ogc Root API
  slug: bureau-of-land-management-ogcroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-ogcroot-api-openapi.yml
- filename: bureau-of-land-management-ogcrootconformance-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Ogc Root Conformance API
  slug: bureau-of-land-management-ogcrootconformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-ogcrootconformance-api-openapi.yml
- filename: bureau-of-land-management-queryable-api-openapi.yml
  format: yaml
  label: Bureau of Land Management Queryable API
  slug: bureau-of-land-management-queryable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-land-management/openapi/bureau-of-land-management-queryable-api-openapi.yml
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
  domain: blm.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:vkeymaster@esri.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcgis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 11 21:10:34 2027 GMT
  host: www.blm.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: gbp-blm-egis.hub.arcgis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: blm-egis.maps.arcgis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bureau of Land Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Land Management, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Land Management
provider_slug: bureau-of-land-management
slug: bureau-of-land-management-domain-security
source_filename: bureau-of-land-management-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blm.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:10:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gbp-blm-egis.hub.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: blm-egis.maps.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blm.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arcgis.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:vkeymaster@esri.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-land-management/security/bureau-of-land-management-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Environment
- Federal Government
- Land
- Resources
- GIS
- Geospatial
- Mining
- Public Lands
- Open Data
- OGC
- Cadastral
- Recreation
- Grazing
- ArcGIS
- DCAT
- Conservation
- Mapping
---
