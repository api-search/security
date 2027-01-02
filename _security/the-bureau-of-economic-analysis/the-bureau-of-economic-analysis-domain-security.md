---
api_specs:
- filename: the-bureau-of-economic-analysis-industry-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Industry API
  slug: the-bureau-of-economic-analysis-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-industry-api-openapi.yml
- filename: the-bureau-of-economic-analysis-international-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis International API
  slug: the-bureau-of-economic-analysis-international-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-international-api-openapi.yml
- filename: the-bureau-of-economic-analysis-metadata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Metadata API
  slug: the-bureau-of-economic-analysis-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-metadata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis National Accounts API
  slug: the-bureau-of-economic-analysis-national-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
- filename: the-bureau-of-economic-analysis-regional-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Regional API
  slug: the-bureau-of-economic-analysis-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-regional-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Data API
  slug: the-bureau-of-economic-analysis-getdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Dataset List API
  slug: the-bureau-of-economic-analysis-getdatasetlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter List API
  slug: the-bureau-of-economic-analysis-getparameterlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values API
  slug: the-bureau-of-economic-analysis-getparametervalues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values Filtered API
  slug: the-bureau-of-economic-analysis-getparametervaluesfiltered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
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
  domain: bea.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.bea.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: apps.bea.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Bureau of Economic Analysis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Bureau of Economic Analysis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: The Bureau of Economic Analysis
provider_slug: the-bureau-of-economic-analysis
slug: the-bureau-of-economic-analysis-domain-security
source_filename: the-bureau-of-economic-analysis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bea.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apps.bea.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bea.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-bureau-of-economic-analysis/security/the-bureau-of-economic-analysis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Economics
- Federal Government
- GDP
- National Accounts
- Open Data
- Statistics
---
