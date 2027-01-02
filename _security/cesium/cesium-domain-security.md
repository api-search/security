---
api_specs:
- filename: cesium-archives-api-openapi.yml
  format: yaml
  label: Cesium Archives API
  slug: cesium-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-archives-api-openapi.yml
- filename: cesium-asset-elements-api-openapi.yml
  format: yaml
  label: Cesium Asset Elements API
  slug: cesium-asset-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-asset-elements-api-openapi.yml
- filename: cesium-assets-api-openapi.yml
  format: yaml
  label: Cesium Assets API
  slug: cesium-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-assets-api-openapi.yml
- filename: cesium-experimental-api-openapi.yml
  format: yaml
  label: Cesium Experimental API
  slug: cesium-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-experimental-api-openapi.yml
- filename: cesium-exports-api-openapi.yml
  format: yaml
  label: Cesium Exports API
  slug: cesium-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-exports-api-openapi.yml
- filename: cesium-labels-api-openapi.yml
  format: yaml
  label: Cesium Labels API
  slug: cesium-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-labels-api-openapi.yml
- filename: cesium-oauth-api-openapi.yml
  format: yaml
  label: Cesium OAuth API
  slug: cesium-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-oauth-api-openapi.yml
- filename: cesium-tokens-api-openapi.yml
  format: yaml
  label: Cesium Tokens API
  slug: cesium-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-tokens-api-openapi.yml
- filename: cesium-user-api-openapi.yml
  format: yaml
  label: Cesium User API
  slug: cesium-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesium/openapi/cesium-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cesium.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: cesium.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: ion.cesium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.cesium.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cesium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cesium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cesium
provider_slug: cesium
slug: cesium-domain-security
source_filename: cesium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cesium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\n- host: ion.cesium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cesium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cesium.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cesium/security/cesium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Geospatial
- 3D
- Platform
- Open Source
---
