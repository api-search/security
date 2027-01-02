---
api_specs:
- filename: openeo-account-management-api-openapi.yml
  format: yaml
  label: openEO Account Management API
  slug: openeo-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-account-management-api-openapi.yml
- filename: openeo-batch-jobs-api-openapi.yml
  format: yaml
  label: openEO Batch Jobs API
  slug: openeo-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-batch-jobs-api-openapi.yml
- filename: openeo-capabilities-api-openapi.yml
  format: yaml
  label: openEO Capabilities API
  slug: openeo-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-capabilities-api-openapi.yml
- filename: openeo-data-processing-api-openapi.yml
  format: yaml
  label: openEO Data Processing API
  slug: openeo-data-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-data-processing-api-openapi.yml
- filename: openeo-eo-data-discovery-api-openapi.yml
  format: yaml
  label: openEO EO Data Discovery API
  slug: openeo-eo-data-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-eo-data-discovery-api-openapi.yml
- filename: openeo-file-storage-api-openapi.yml
  format: yaml
  label: openEO File Storage API
  slug: openeo-file-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-file-storage-api-openapi.yml
- filename: openeo-orders-api-openapi.yml
  format: yaml
  label: openEO Orders API
  slug: openeo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-orders-api-openapi.yml
- filename: openeo-process-discovery-api-openapi.yml
  format: yaml
  label: openEO Process Discovery API
  slug: openeo-process-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-process-discovery-api-openapi.yml
- filename: openeo-secondary-services-api-openapi.yml
  format: yaml
  label: openEO Secondary Services API
  slug: openeo-secondary-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-secondary-services-api-openapi.yml
- filename: openeo-user-defined-processes-api-openapi.yml
  format: yaml
  label: openEO User-Defined Processes API
  slug: openeo-user-defined-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-user-defined-processes-api-openapi.yml
- filename: openeo-workspaces-api-openapi.yml
  format: yaml
  label: openEO Workspaces API
  slug: openeo-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openeo/openapi/openeo-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openeo.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 06:09:53 2027 GMT
  host: openeo.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 10:13:19 2027 GMT
  host: api.openeo.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: openEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for openEO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: openEO
provider_slug: openeo
slug: openeo-domain-security
source_filename: openeo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openeo.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:09:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.openeo.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:13:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: openeo.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openeo/security/openeo-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Earth Observation
- Geospatial
- Remote Sensing
- Cloud Processing
- Open Source
- API Specification
- Data Cubes
---
