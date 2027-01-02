---
api_specs:
- filename: geoinsight-collection-id-api-openapi.yml
  format: yaml
  label: GeoInsight Collection ID API
  slug: geoinsight-collection-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-collection-id-api-openapi.yml
- filename: geoinsight-collections-api-openapi.yml
  format: yaml
  label: GeoInsight Collections API
  slug: geoinsight-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-collections-api-openapi.yml
- filename: geoinsight-data-api-openapi.yml
  format: yaml
  label: GeoInsight Data API
  slug: geoinsight-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-data-api-openapi.yml
- filename: geoinsight-dggrs-id-api-openapi.yml
  format: yaml
  label: GeoInsight DGGRS ID API
  slug: geoinsight-dggrs-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-dggrs-id-api-openapi.yml
- filename: geoinsight-dggs-api-openapi.yml
  format: yaml
  label: GeoInsight DGGS API
  slug: geoinsight-dggs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-dggs-api-openapi.yml
- filename: geoinsight-items-api-openapi.yml
  format: yaml
  label: GeoInsight Items API
  slug: geoinsight-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-items-api-openapi.yml
- filename: geoinsight-root-api-openapi.yml
  format: yaml
  label: GeoInsight Root API
  slug: geoinsight-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-root-api-openapi.yml
- filename: geoinsight-zone-id-api-openapi.yml
  format: yaml
  label: GeoInsight Zone ID API
  slug: geoinsight-zone-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-zone-id-api-openapi.yml
- filename: geoinsight-zones-api-openapi.yml
  format: yaml
  label: GeoInsight Zones API
  slug: geoinsight-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-zones-api-openapi.yml
- filename: geoinsight-concept-id-api-openapi.yml
  format: yaml
  label: GeoInsight Concept ID API
  slug: geoinsight-concept-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-concept-id-api-openapi.yml
- filename: geoinsight-concepts-api-openapi.yml
  format: yaml
  label: GeoInsight Concepts API
  slug: geoinsight-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-concepts-api-openapi.yml
- filename: geoinsight-conformance-api-openapi.yml
  format: yaml
  label: GeoInsight Conformance API
  slug: geoinsight-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-conformance-api-openapi.yml
- filename: geoinsight-orders-api-openapi.yml
  format: yaml
  label: GeoInsight Orders API
  slug: geoinsight-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoinsight/openapi/geoinsight-orders-api-openapi.yml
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
  domain: geoinsight.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 05:32:39 2027 GMT
  host: geoinsight.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.geoinsight.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GeoInsight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GeoInsight, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GeoInsight
provider_slug: geoinsight
slug: geoinsight-domain-security
source_filename: geoinsight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geoinsight.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 05:32:39 2027 GMT\n  hsts: false\n- host: api.geoinsight.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: geoinsight.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geoinsight/security/geoinsight-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Geospatial
- DGGS
- Discrete Global Grid System
- Earth Observation
- Remote Sensing
- Spatial Data
- GIS
- Artificial Intelligence
- Machine Learning
- Analysis-ready data
- Spatial Tokens
- Sentinel-2
- Copernicus
- OGC
- STAC
- GeoParquet
- H3
---
