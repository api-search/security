---
api_specs:
- filename: cloudrf-account-api-openapi.yml
  format: yaml
  label: CloudRF Account API
  slug: cloudrf-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-account-api-openapi.yml
- filename: cloudrf-analyse-api-openapi.yml
  format: yaml
  label: CloudRF Analyse API
  slug: cloudrf-analyse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-analyse-api-openapi.yml
- filename: cloudrf-create-api-openapi.yml
  format: yaml
  label: CloudRF Create API
  slug: cloudrf-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-create-api-openapi.yml
- filename: cloudrf-manage-api-openapi.yml
  format: yaml
  label: CloudRF Manage API
  slug: cloudrf-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-manage-api-openapi.yml
- filename: cloudrf-satellite-api-openapi.yml
  format: yaml
  label: CloudRF Satellite API
  slug: cloudrf-satellite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-satellite-api-openapi.yml
- filename: cloudrf-template-api-openapi.yml
  format: yaml
  label: CloudRF Template API
  slug: cloudrf-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-template-api-openapi.yml
- filename: cloudrf-3-d-api-openapi.yml
  format: yaml
  label: CloudRF 3 D API
  slug: cloudrf-3-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudrf/openapi/cloudrf-3-d-api-openapi.yml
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
  domain: cloudrf.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 10 21:52:41 2027 GMT
  host: cloudrf.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 08:29:17 2027 GMT
  host: api.cloudrf.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: dev.cloudrf.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudRF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudRF, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CloudRF
provider_slug: cloudrf
slug: cloudrf-domain-security
source_filename: cloudrf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudrf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:52:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.cloudrf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:29:17 2027 GMT\n  hsts: false\n- host: dev.cloudrf.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cloudrf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudrf/security/cloudrf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Coverage Modeling
- HF Propagation
- Mesh Network
- Radio Frequency
- RF
- Satellite
- Signal Analysis
- Telecommunications
- Wireless Planning
---
