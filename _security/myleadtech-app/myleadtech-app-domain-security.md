---
api_specs:
- filename: myleadtech-app-answers-api-openapi.yml
  format: yaml
  label: MyLeadTech Answers API
  slug: myleadtech-app-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-answers-api-openapi.yml
- filename: myleadtech-app-catalog-api-openapi.yml
  format: yaml
  label: MyLeadTech Catalog API
  slug: myleadtech-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-catalog-api-openapi.yml
- filename: myleadtech-app-documents-api-openapi.yml
  format: yaml
  label: MyLeadTech Documents API
  slug: myleadtech-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-documents-api-openapi.yml
- filename: myleadtech-app-downloads-api-openapi.yml
  format: yaml
  label: MyLeadTech Downloads API
  slug: myleadtech-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-downloads-api-openapi.yml
- filename: myleadtech-app-equipment-api-openapi.yml
  format: yaml
  label: MyLeadTech Equipment API
  slug: myleadtech-app-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-equipment-api-openapi.yml
- filename: myleadtech-app-fault-codes-api-openapi.yml
  format: yaml
  label: MyLeadTech Fault Codes API
  slug: myleadtech-app-fault-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-fault-codes-api-openapi.yml
- filename: myleadtech-app-health-api-openapi.yml
  format: yaml
  label: MyLeadTech Health API
  slug: myleadtech-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-health-api-openapi.yml
- filename: myleadtech-app-search-api-openapi.yml
  format: yaml
  label: MyLeadTech Search API
  slug: myleadtech-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-search-api-openapi.yml
- filename: myleadtech-app-sources-api-openapi.yml
  format: yaml
  label: MyLeadTech Sources API
  slug: myleadtech-app-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-sources-api-openapi.yml
- filename: myleadtech-app-usage-api-openapi.yml
  format: yaml
  label: MyLeadTech Usage API
  slug: myleadtech-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-usage-api-openapi.yml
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
  domain: myleadtech.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 10:51:48 2027 GMT
  host: myleadtech.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 10:52:05 2027 GMT
  host: api.myleadtech.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MyLeadTech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyLeadTech, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MyLeadTech
provider_slug: myleadtech-app
slug: myleadtech-app-domain-security
source_filename: myleadtech-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myleadtech.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 10:51:48 2027 GMT\n  hsts: false\n- host: api.myleadtech.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:52:05 2027 GMT\n  hsts: null\ndomains:\n- domain: myleadtech.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myleadtech-app/security/myleadtech-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- HVAC
- Artificial Intelligence
- Troubleshooting
- Service Manuals
- Technology
- Company
---
