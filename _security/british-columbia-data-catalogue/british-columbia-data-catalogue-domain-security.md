---
api_specs:
- filename: british-columbia-data-catalogue-tags-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Tags API
  slug: british-columbia-data-catalogue-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-tags-api-openapi.yml
- filename: british-columbia-data-catalogue-action-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Action API
  slug: british-columbia-data-catalogue-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-action-api-openapi.yml
- filename: british-columbia-data-catalogue-facebookposts-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Facebook Posts API
  slug: british-columbia-data-catalogue-facebookposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-facebookposts-api-openapi.yml
- filename: british-columbia-data-catalogue-home-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Home API
  slug: british-columbia-data-catalogue-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-home-api-openapi.yml
- filename: british-columbia-data-catalogue-ministries-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Ministries API
  slug: british-columbia-data-catalogue-ministries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-ministries-api-openapi.yml
- filename: british-columbia-data-catalogue-newsletters-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Newsletters API
  slug: british-columbia-data-catalogue-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-newsletters-api-openapi.yml
- filename: british-columbia-data-catalogue-posts-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Posts API
  slug: british-columbia-data-catalogue-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-posts-api-openapi.yml
- filename: british-columbia-data-catalogue-sectors-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Sectors API
  slug: british-columbia-data-catalogue-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-sectors-api-openapi.yml
- filename: british-columbia-data-catalogue-services-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Services API
  slug: british-columbia-data-catalogue-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-services-api-openapi.yml
- filename: british-columbia-data-catalogue-slides-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Slides API
  slug: british-columbia-data-catalogue-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-slides-api-openapi.yml
- filename: british-columbia-data-catalogue-themes-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Themes API
  slug: british-columbia-data-catalogue-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-themes-api-openapi.yml
- filename: british-columbia-data-catalogue-resource-links-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Resource Links API
  slug: british-columbia-data-catalogue-resource-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-resource-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: true
  domain: bc.ca
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: catalogue.data.gov.bc.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: news.api.gov.bc.ca
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: www2.gov.bc.ca
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: British Columbia Data Catalogue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for British Columbia Data Catalogue, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: British Columbia Data Catalogue
provider_slug: british-columbia-data-catalogue
slug: british-columbia-data-catalogue-domain-security
source_filename: british-columbia-data-catalogue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: catalogue.data.gov.bc.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\n- host: news.api.gov.bc.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: www2.gov.bc.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: bc.ca\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/british-columbia-data-catalogue/security/british-columbia-data-catalogue-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Open Data
- Government
- Canadian Government
- British Columbia
- Provincial Data
- CKAN
- Geospatial
- OGC
- WMS
- WFS
- Dataset Search
- Public Sector
---
