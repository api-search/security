---
api_specs:
- filename: bureau-of-reclamation-catalog-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Catalog API
  slug: bureau-of-reclamation-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-catalog-api-openapi.yml
- filename: bureau-of-reclamation-locations-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Locations API
  slug: bureau-of-reclamation-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-locations-api-openapi.yml
- filename: bureau-of-reclamation-model-runs-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Model Runs API
  slug: bureau-of-reclamation-model-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-model-runs-api-openapi.yml
- filename: bureau-of-reclamation-parameters-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Parameters API
  slug: bureau-of-reclamation-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-parameters-api-openapi.yml
- filename: bureau-of-reclamation-reference-data-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Reference Data API
  slug: bureau-of-reclamation-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-reference-data-api-openapi.yml
- filename: bureau-of-reclamation-results-api-openapi.yml
  format: yaml
  label: Bureau of Reclamation Results API
  slug: bureau-of-reclamation-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-reclamation/openapi/bureau-of-reclamation-results-api-openapi.yml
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
  domain: usbr.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: www.usbr.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: data.usbr.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bureau of Reclamation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Reclamation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Reclamation
provider_slug: bureau-of-reclamation
slug: bureau-of-reclamation-domain-security
source_filename: bureau-of-reclamation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usbr.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: null\n- host: data.usbr.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usbr.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-reclamation/security/bureau-of-reclamation-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Energy
- Federal Government
- Infrastructure
- Water
- Hydrology
- Reservoirs
---
