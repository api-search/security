---
api_specs:
- filename: unity-catalog-catalogs-api-openapi.yml
  format: yaml
  label: Unity Catalog Catalogs API
  slug: unity-catalog-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-catalogs-api-openapi.yml
- filename: unity-catalog-credentials-api-openapi.yml
  format: yaml
  label: Unity Catalog Credentials API
  slug: unity-catalog-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-credentials-api-openapi.yml
- filename: unity-catalog-deltacommits-api-openapi.yml
  format: yaml
  label: Unity Catalog Delta Commits API
  slug: unity-catalog-deltacommits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-deltacommits-api-openapi.yml
- filename: unity-catalog-external-locations-api-openapi.yml
  format: yaml
  label: Unity Catalog External Locations API
  slug: unity-catalog-external-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-external-locations-api-openapi.yml
- filename: unity-catalog-functions-api-openapi.yml
  format: yaml
  label: Unity Catalog Functions API
  slug: unity-catalog-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-functions-api-openapi.yml
- filename: unity-catalog-grants-api-openapi.yml
  format: yaml
  label: Unity Catalog Grants API
  slug: unity-catalog-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-grants-api-openapi.yml
- filename: unity-catalog-metastores-api-openapi.yml
  format: yaml
  label: Unity Catalog Metastores API
  slug: unity-catalog-metastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-metastores-api-openapi.yml
- filename: unity-catalog-schemas-api-openapi.yml
  format: yaml
  label: Unity Catalog Schemas API
  slug: unity-catalog-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-schemas-api-openapi.yml
- filename: unity-catalog-tables-api-openapi.yml
  format: yaml
  label: Unity Catalog Tables API
  slug: unity-catalog-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-tables-api-openapi.yml
- filename: unity-catalog-temporarycredentials-api-openapi.yml
  format: yaml
  label: Unity Catalog Temporary Credentials API
  slug: unity-catalog-temporarycredentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-temporarycredentials-api-openapi.yml
- filename: unity-catalog-volumes-api-openapi.yml
  format: yaml
  label: Unity Catalog Volumes API
  slug: unity-catalog-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-volumes-api-openapi.yml
- filename: unity-catalog-model-versions-api-openapi.yml
  format: yaml
  label: Unity Catalog Model Versions API
  slug: unity-catalog-model-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-model-versions-api-openapi.yml
- filename: unity-catalog-registered-models-api-openapi.yml
  format: yaml
  label: Unity Catalog Registered Models API
  slug: unity-catalog-registered-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unity-catalog/openapi/unity-catalog-registered-models-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unitycatalog.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 22:07:47 2027 GMT
  host: www.unitycatalog.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 11:24:01 2027 GMT
  host: go.unitycatalog.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 22:07:47 2027 GMT
  host: api.unitycatalog.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unity Catalog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unity Catalog, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Unity Catalog
provider_slug: unity-catalog
slug: unity-catalog-domain-security
source_filename: unity-catalog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unitycatalog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:07:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: go.unitycatalog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:24:01 2027 GMT\n  hsts: null\n- host: api.unitycatalog.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:07:47 2027 GMT\n  hsts: null\ndomains:\n- domain: unitycatalog.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/unity-catalog/security/unity-catalog-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Artificial Intelligence
- Catalog
- Governance
- Multi-Modal
---
