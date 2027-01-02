---
api_specs:
- filename: esa-bulk-transaction-extension-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Bulk Transaction Extension API
  slug: esa-bulk-transaction-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-bulk-transaction-extension-api-openapi.yml
- filename: esa-collections-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Collections API
  slug: esa-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-collections-api-openapi.yml
- filename: esa-conformance-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Conformance API
  slug: esa-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-conformance-api-openapi.yml
- filename: esa-copernicus-data-space-ecosystem-cdse-asset-level-stac-catalogue-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Copernicus Data Space Ecosystem (CDSE) Asset Level STAC Catalogue API
  slug: esa-copernicus-data-space-ecosystem-cdse-asset-level-stac-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-copernicus-data-space-ecosystem-cdse-asset-level-stac-catalogue-api-openapi.yml
- filename: esa-filter-extension-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Filter Extension API
  slug: esa-filter-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-filter-extension-api-openapi.yml
- filename: esa-liveliness-readiness-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Liveliness/Readiness API
  slug: esa-liveliness-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-liveliness-readiness-api-openapi.yml
- filename: esa-search-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Search API
  slug: esa-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-search-api-openapi.yml
- filename: esa-transaction-extension-api-openapi.yml
  format: yaml
  label: European Space Agency (ESA) Transaction Extension API
  slug: esa-transaction-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esa/openapi/esa-transaction-extension-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: esa.int
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: copernicus.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: www.esa.int
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  9 23:59:59 2027 GMT
  host: documentation.dataspace.copernicus.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  9 23:59:59 2027 GMT
  host: catalogue.dataspace.copernicus.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: European Space Agency (ESA) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for European Space Agency (ESA), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: European Space Agency (ESA)
provider_slug: esa
slug: esa-domain-security
source_filename: esa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.esa.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: documentation.dataspace.copernicus.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 23:59:59 2027 GMT\n  hsts: false\n- host: catalogue.dataspace.copernicus.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: esa.int\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: copernicus.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esa/security/esa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Earth Observation
- Copernicus
- Sentinel
- Space Weather
- Astronomy
- Satellite Data
- Climate
- Geospatial
- STAC
- OData
- Remote Sensing
---
