---
api_specs:
- filename: fulcradynamics-com-annotations-api-openapi.yml
  format: yaml
  label: Fulcra Annotations API
  slug: fulcradynamics-com-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-annotations-api-openapi.yml
- filename: fulcradynamics-com-calendars-api-openapi.yml
  format: yaml
  label: Fulcra Calendars API
  slug: fulcradynamics-com-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-calendars-api-openapi.yml
- filename: fulcradynamics-com-data-api-openapi.yml
  format: yaml
  label: Fulcra Data API
  slug: fulcradynamics-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-data-api-openapi.yml
- filename: fulcradynamics-com-data-types-api-openapi.yml
  format: yaml
  label: Fulcra Data Types API
  slug: fulcradynamics-com-data-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-data-types-api-openapi.yml
- filename: fulcradynamics-com-file-uploads-api-openapi.yml
  format: yaml
  label: Fulcra file uploads API
  slug: fulcradynamics-com-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-file-uploads-api-openapi.yml
- filename: fulcradynamics-com-files-api-openapi.yml
  format: yaml
  label: Fulcra Files API
  slug: fulcradynamics-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-files-api-openapi.yml
- filename: fulcradynamics-com-ingest-api-openapi.yml
  format: yaml
  label: Fulcra Ingest API
  slug: fulcradynamics-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-ingest-api-openapi.yml
- filename: fulcradynamics-com-location-api-openapi.yml
  format: yaml
  label: Fulcra Location API
  slug: fulcradynamics-com-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-location-api-openapi.yml
- filename: fulcradynamics-com-sleep-api-openapi.yml
  format: yaml
  label: Fulcra Sleep API
  slug: fulcradynamics-com-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-sleep-api-openapi.yml
- filename: fulcradynamics-com-tags-api-openapi.yml
  format: yaml
  label: Fulcra Tags API
  slug: fulcradynamics-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-tags-api-openapi.yml
- filename: fulcradynamics-com-user-api-openapi.yml
  format: yaml
  label: Fulcra User API
  slug: fulcradynamics-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fulcradynamics-com/openapi/fulcradynamics-com-user-api-openapi.yml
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
  domain: fulcradynamics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 17 13:40:04 2027 GMT
  host: fulcradynamics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 04:49:33 2027 GMT
  host: docs.fulcradynamics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 04:49:33 2027 GMT
  host: api.fulcradynamics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fulcra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fulcra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fulcra
provider_slug: fulcradynamics-com
slug: fulcradynamics-com-domain-security
source_filename: fulcradynamics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fulcradynamics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:40:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fulcradynamics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:49:33 2027 GMT\n  hsts: false\n- host: api.fulcradynamics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:49:33 2027 GMT\n  hsts: null\ndomains:\n- domain: fulcradynamics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fulcradynamics-com/security/fulcradynamics-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Context
- Backend
- Agents
- Platform
---
