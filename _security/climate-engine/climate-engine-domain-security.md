---
api_specs:
- filename: climate-engine-home-api-openapi.yml
  format: yaml
  label: Climate Engine Home API
  slug: climate-engine-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-home-api-openapi.yml
- filename: climate-engine-metadata-api-openapi.yml
  format: yaml
  label: Climate Engine Metadata API
  slug: climate-engine-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-metadata-api-openapi.yml
- filename: climate-engine-reports-api-openapi.yml
  format: yaml
  label: Climate Engine Reports API
  slug: climate-engine-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-reports-api-openapi.yml
- filename: climate-engine-raster-export-api-openapi.yml
  format: yaml
  label: Climate Engine Raster/export API
  slug: climate-engine-raster-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-raster-export-api-openapi.yml
- filename: climate-engine-raster-mapid-api-openapi.yml
  format: yaml
  label: Climate Engine Raster/mapid API
  slug: climate-engine-raster-mapid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-raster-mapid-api-openapi.yml
- filename: climate-engine-zonal-stats-api-openapi.yml
  format: yaml
  label: Climate Engine Zonal Stats API
  slug: climate-engine-zonal-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-zonal-stats-api-openapi.yml
- filename: climate-engine-time-series-api-openapi.yml
  format: yaml
  label: Climate Engine Time Series API
  slug: climate-engine-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-engine/openapi/climate-engine-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: climateengine.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: climateengine.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 03:28:02 2027 GMT
  host: www.climateengine.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 09:44:46 2027 GMT
  host: api.climateengine.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Climate Engine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Climate Engine, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Climate Engine
provider_slug: climate-engine
slug: climate-engine-domain-security
source_filename: climate-engine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.climateengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:28:02 2027 GMT\n  hsts: null\n- host: api.climateengine.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 09:44:46 2027 GMT\n  hsts: null\ndomains:\n- domain: climateengine.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: climateengine.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/climate-engine/security/climate-engine-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Climate
- Geospatial
- Remote Sensing
- Satellite
- Earth Observation
---
